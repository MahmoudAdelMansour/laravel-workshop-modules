# URL Shortener: reference HLD

A complete answer to the Week 1 task. It handles 100M new links a month and about 4,000 redirects a second. The design keeps redirects on a cache-first path, takes short codes from a key generation service, and stores links in a replicated key-value store. Every number below is derived in Part 2.

**\~40/s**writes (avg)

**\~4,000/s**redirects (avg), \~12K/s peak

**3 TB**5-year data, 9 TB with 3 replicas

**\~35 GB**Redis cache

**7 chars**Base62 code, 3.5T keys

**302**redirect status

[1. Requirements](#req)[2. Capacity](#cap)[3. Architecture](#hld)[Create flow](#create)[Redirect flow](#redirect)[4. Key decisions](#dec)[Common mistakes](#mistakes)

## 1. Requirements

V1 keeps only what a user needs to create a link and have it work. Analytics and payments are designed for, but deferred.

### Functional

| # | Requirement | V1 |
| --- | --- | --- |
| F1 | Create a short link from a long URL | In |
| F2 | Visiting the short link redirects to the original URL | In |
| F3 | Optional custom alias, rejected if taken | In |
| F4 | Optional expiry date. An expired link returns "link expired" | In |
| F5 | Sign up and log in with email and password | In |
| F6 | List and delete my own links | In |
| F7 | Click analytics (count, country, referrer) | Out |
| F8 | Edit a link's destination | Out |
| F9 | Social login, paid plans, QR codes | Out |

### Why these are out of v1

**Analytics** needs an event pipeline (queue, workers, a write-heavy store) that roughly doubles the system's scope. The diagram leaves a dashed hook for it.

**Editing a destination** breaks the "a short link always means one thing" promise and makes cache invalidation harder. Users can delete the link and create a new one.

**Social login and payments** add third-party dependencies and don't test the core value.

### Non-functional, each with a target

| Quality | Target |
| --- | --- |
| Redirect latency | p99 under 100 ms end to end, under 20 ms server time on a cache hit |
| Create latency | p99 under 300 ms |
| Availability | Redirect 99.99% (about 4 min down a month). Create 99.9% |
| Throughput | 100M creates a month (\~40/s). \~4,000 redirects/s average, 12,000/s peak |
| Durability | Zero lost links: once 201 is returned, the link survives losing a node or a whole AZ |
| Uniqueness | Zero duplicate codes. Codes are 7 chars and not sequential, so they can't be guessed |
| Retention | Links without an expiry are kept 5 years |
| Abuse | Max 100 creates per user per hour. Known-malicious URLs rejected |

**Ask the class**Why is redirect availability higher than create? A failed create means one user retries. A failed redirect breaks every link already printed, emailed or posted.

## 2. Capacity estimation

The 100M per month figure counts **new URLs, so it is the write count**. Reads are 100 times that. Most estimation mistakes come from splitting 100M into reads and writes, which makes every result 100 times too small.

| Quantity | Working | Result |
| --- | --- | --- |
| Seconds in a month | 30 × 86,400 | 2.59M s |
| Writes / s | 100M ÷ 2.59M | 38.6 ≈ 40/s |
| Reads / s | 40 × 100 | ≈ 4,000/s |
| Peak (×3) | Traffic is uneven through the day | 120 w/s, 12K r/s |
| Links in 5 years | 100M × 12 × 5 | 6 billion |
| Storage, 5 years | 6B × 500 B | 3 TB |
| With replication | 3 TB × 3 replicas | 9 TB disk |
| Bandwidth in | 40/s × 500 B | 20 KB/s |
| Bandwidth out | 4,000/s × 500 B | 2 MB/s |
| Cache size | 20% of daily reads: 4,000 × 86,400 × 0.2 × 500 B | ≈ 35 GB |
| DB reads after cache | 4,000/s × 10% miss rate | ≈ 400/s |
| Code length | 62⁶ = 56.8B, 62⁷ = 3.5T, need 6B | 7 chars |

**What the numbers tell us.** The load is small for writes but heavy and spiky for reads, so the design puts its effort into the read path. 35 GB fits on a single Redis node, so a primary with a replica is enough. 3 TB is too big to keep comfortably on one database server for 5 years, so the store should partition horizontally.

**Sanity check to teach**Multiply your answer back. 40 writes/s × 2.59M s ≈ 100M a month, which matches the input. If you get 1M, you divided by the read ratio when you shouldn't have.

## 3. Architecture

Every tier has at least two copies, so no single box can take the service down. Solid lines are v1. Dashed lines are the analytics hook for v2.

```mermaid
flowchart LR
  C["Clientbrowser or app"] --> DNS["DNS"]
  C --> LB["Load balanceractive + standbyTLS, rate limit"]
  LB --> API["API servers ×Nstateless, autoscaledacross 3 AZs"]
  API -- "1. cache-aside read" --> R[("Redisprimary + replica~35 GB, LRU")]
  API -- "2. read on miss, write on create" --> DB[("Cassandra clusterRF = 3 across 3 AZslinks_by_code, links_by_user, users")]
  API -- "fetch 1,000 keys when local batch is empty" --> KGS["Key Generation Service ×2"]
  KGS --> KDB[("Key storepre-generated unused keys")]
  API -. "v2: click event" .-> Q[["Message queue"]]
  Q -.-> W["Analytics workers"]
  W -.-> ADB[("Analytics store")]
```

### Role of each component

| Component | Role in this design | Why it is there |
| --- | --- | --- |
| **DNS** | Resolves the short domain to the load balancers | Short domain (e.g. `sho.rt`) keeps links short |
| **Load balancer** | Terminates TLS, health-checks servers, routes to any healthy one, applies rate limits | Spreads 12K r/s peak. Active + standby pair so it is not a SPOF |
| **API servers** | Validate input, assign codes, read and write links, return 302 or 201 | Stateless, so any server serves any request and we add servers to scale |
| **Redis** | Holds `code → long_url, expires_at` for hot links. Also stores idempotency keys | \~90% of redirects never touch the DB, which keeps p99 under 100 ms |
| **Cassandra** | Source of truth for links and users. Each row stored on 3 nodes in 3 AZs | Fast key lookups, scales horizontally to 9 TB, survives an AZ loss |
| **KGS + key store** | Pre-generates random 7-char keys and hands each API server a batch of 1,000 | No collisions and no guessable sequence, without a DB round trip per create |
| **Queue + workers** (v2) | Receive click events after the redirect is sent | Analytics never slows the redirect |

### Data model

Cassandra tables are designed around the queries they answer. Each query gets its own table.

```
links_by_code   PRIMARY KEY (code)
  code, long_url, user_id, created_at, expires_at     -- row TTL = expiry, if set
  → answers: redirect, uniqueness check

links_by_user   PRIMARY KEY ((user_id), created_at DESC, code)
  user_id, created_at, code, long_url
  → answers: "list my links"

users           PRIMARY KEY (email)
  email, user_id, password_hash, created_at
```

### API

| Endpoint | Responses |
| --- | --- |
| `POST /api/links` | 201 created · 400 invalid URL · 409 alias taken · 429 rate limited |
| `GET /{code}` | 302 to the long URL · 404 unknown · 410 expired |
| `GET /api/links?cursor=…` | 200, my links newest first, paginated |
| `DELETE /api/links/{code}` | 204. Deletes from both tables **and the cache** |

## Flow A: create a short link

```mermaid
sequenceDiagram
  autonumber
  participant C as Client
  participant LB as Load balancer
  participant A as API server
  participant R as Redis
  participant K as KGS
  participant DB as Cassandra
  C->>LB: POST /api/links (long_url, alias?, expires_at?) + Idempotency-Key
  LB->>A: Route to a healthy server
  A->>A: Auth, rate limit, validate URL
  A->>R: GET idempotency key
  R-->>A: Not found, so this is a first attempt
  alt Custom alias given
    A->>A: code = alias
  else Generated
    opt Local batch is empty
      A->>K: Fetch next 1,000 keys
      K-->>A: Batch of unused keys
    end
    A->>A: code = next key from batch
  end
  A->>DB: INSERT links_by_code IF NOT EXISTS (TTL = expiry)
  DB-->>A: Applied
  A->>DB: INSERT links_by_user
  A->>R: SET idempotency key = response, 24h
  A-->>C: 201 Created, short_url
```

1. **Request.** The client sends the long URL with an optional alias and expiry. It also sends an `Idempotency-Key`, so a double-click creates one link, not two.
2. **Validate.** Check that the user is logged in and under 100 creates an hour. Accept only `http/https` URLs up to 2,048 chars, never our own domain, and nothing on the malware blocklist.
3. **Choose a code.** Use the alias if one is given. Otherwise take the next key from the server's in-memory batch, which costs no network call 999 times out of 1,000.

4. **Write once, safely.** `IF NOT EXISTS` makes the insert fail if the code is already taken. For an alias, return 409. For a generated key (rare, if it matches an existing alias), take the next key and retry.
5. **Index for the owner.** Write the row into `links_by_user` so "my links" is a single query.
6. **Respond 201.** The cache is not warmed here. Cache-aside fills it on the first click, so unpopular links never use memory.

## Flow B: redirect

```mermaid
sequenceDiagram
  autonumber
  participant B as Browser
  participant LB as Load balancer
  participant A as API server
  participant R as Redis
  participant DB as Cassandra
  B->>LB: GET /aZ3kP9x
  LB->>A: Route to a healthy server
  A->>R: GET link:aZ3kP9x
  alt Cache hit, about 90%
    R-->>A: long_url, expires_at
  else Cache miss
    R-->>A: nil
    A->>DB: SELECT from links_by_code by code
    DB-->>A: Row, or nothing
    A->>R: SET link:code, TTL = min(24h, time until expiry)
  end
  alt Not found
    A-->>B: 404 Not Found (marker cached 60s)
  else Expired
    A-->>B: 410 Gone
  else Valid
    A-->>B: 302 Found, Location = long_url
  end
  B->>B: Browser opens the original site
  A-)A: v2: publish click event to queue, after responding
```

1. **Look in the cache first.** A hit answers in about 1 ms. The app server, not the database, reads and fills the cache (cache-aside).
2. **On a miss, read the database.** Then cache the result with a TTL that never outlives the link. Unknown codes are cached briefly too, so a bot can't hammer the database with random codes.

3. **Check expiry on every request.** An expired link returns 410 Gone, even if it is still cached.
4. **Return 302, not 301.** Browsers store a 301 permanently and stop asking us. Expiry, deletion and future analytics would then stop working for that browser.

**Ask the class**Why not put a CDN in front and cache redirects at the edge? It would cut latency, but the CDN would keep serving deleted or expired links, and we would lose clicks for analytics. A CDN fits only if we accept that trade-off with a short edge TTL.

## 4. Key decisions

### How short codes are generated

| Approach | How | Strength | Weakness |
| --- | --- | --- | --- |
| Hash | MD5 or SHA of the URL, Base62, keep 7 chars | Simple, no coordination | Truncation causes collisions. Needs a check and a retry with a salt. Same URL from 2 users gives the same code |
| Counter | Global ID, encoded in Base62 | Never collides, compact | Codes are guessable in sequence. The counter must be coordinated across servers |
| Pre-generated keys (KGS) | Random keys made offline, handed out in batches | No collisions, not guessable, no work at create time | One more service to run. A crashed server loses its unused batch |

**Decision: KGS.** It meets the uniqueness and not-guessable NFRs with no work on the create path. Losing up to 1,000 keys when a server crashes is harmless, since we need 6B keys out of 3.5T. KGS runs as two instances, each claiming batches atomically from the key store, so it is not a SPOF.

### SQL or NoSQL

**Decision: NoSQL (Cassandra or DynamoDB).** The hot query is a lookup by one key. There are no joins, the data grows to 9 TB, and we need writes to survive an AZ loss. A key-value store partitions by `code` and replicates out of the box. Row TTL handles expiry for free.

**What we give up.** No joins or multi-row transactions. The user-to-links relation becomes a second table, written alongside the first. PostgreSQL with read replicas would also work at 3 TB, with sharding added later. That is an acceptable answer if it is justified the same way.

### Caching and eviction

**Cache-aside Redis between the API servers and the database**, about 35 GB, so 1 primary + 1 replica with Sentinel failover. Clicks are heavily skewed: a few new or viral links get most traffic, which is why a 20% cache gives about a 90% hit rate.

**Eviction: LRU** (`allkeys-lru`). A link's traffic is highest just after it is shared, so recently used is the best predictor. LFU would keep last month's viral link after it went quiet. **Each entry's TTL is min(24h, time until expiry)**, so the cache never serves an expired link. Delete also removes the cache key.

### Single points of failure, and how each is removed

| Component | If only one | Fix |
| --- | --- | --- |
| Load balancer | Whole service down | Active + standby pair with a floating IP, or a managed LB across AZs |
| API server | Whole service down | N stateless servers in 3 AZs. The LB removes unhealthy ones |
| Database | Misses and creates fail, data can be lost | Replication factor 3 across 3 AZs, quorum reads and writes |
| Redis | All 4K r/s fall on the DB at once | Replica with Sentinel failover. The DB is sized to survive a cold cache briefly |
| KGS | Creates stop once batches run out | 2 instances. Each server holds 1,000 spare keys, which gives minutes of buffer |

The SPOF answer needs two parts. First, name the specific box in your own diagram. Then show the fix in the diagram too, not only in the text.

## Common mistakes from submissions

| Mistake | Why it's wrong | Correct version |
| --- | --- | --- |
| Split 100M into reads and writes | 100M is new URLs, so it is the write count | 40 w/s, 4,000 r/s, 3 TB |
| Arrow from DB to cache | A database doesn't push to the cache | The app server reads the DB, then writes the cache |
| 301 redirect with expiry | Browsers cache a 301 forever | 302, plus 410 for expired links |
| Cache with no TTL | Expired or deleted links keep redirecting | TTL no longer than the link's remaining life, and delete clears the cache |
| "Unique constraint" as the collision plan | It detects a collision but doesn't resolve it | Say what happens next: retry with a salt, or use KGS |
| "Encrypted" short code | Base62 is encoding, which anyone can reverse | "Unique and not guessable" |
| NFRs with no numbers | You can't test "fast" or "secure" | p99 under 100 ms, 99.99%, 0 lost links |
| One box per component | The whole diagram is a SPOF | Draw replicas and say how many |
| Delayed queue message for expiry | Queues aren't built to hold messages for a day | Check expires_at on read, plus DB TTL or a scheduled job |

Mermaid source for students

Paste into [mermaid.live](https://mermaid.live) to edit. The architecture diagram:

```
flowchart LR
  C["Client<br/>browser or app"] --> DNS["DNS"]
  C --> LB["Load balancer<br/>active + standby<br/>TLS, rate limit"]
  LB --> API["API servers ×N<br/>stateless, autoscaled<br/>across 3 AZs"]
  API -- "1. cache-aside read" --> R[("Redis<br/>primary + replica<br/>~35 GB, LRU")]
  API -- "2. read on miss, write on create" --> DB[("Cassandra cluster<br/>RF = 3 across 3 AZs")]
  API -- "fetch 1,000 keys when batch is empty" --> KGS["Key Generation Service ×2"]
  KGS --> KDB[("Key store")]
  API -. "v2: click event" .-> Q[["Message queue"]]
  Q -.-> W["Analytics workers"]
  W -.-> ADB[("Analytics store")]
```

Reference solution for Init Plan · Week 1 · Design a URL Shortener (HLD). Numbers assume 30-day months, 500 B per record, a 3× peak factor and a 90% cache hit rate.
