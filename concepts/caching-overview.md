# Caching Overview

## 26-11-2026

### What is caching?

- Caching is a technique used to store frequently accessed or compute heavy data in storage layer.
- It imporves the application performance by reducing the number requests made to slower data sources such as databases, apis, storage systems etc
- There are two types of cache. Local which is local to the application instance. Global like redis which is shared amongst the all app instances.
- Cache help reduce the response time as well as the load on the DB.

### Flow of cache enabled api

- Request hits the application server
- Server checks whether data is available at the cache level
- If yes then it is a cache hit and the response is returned from the data available in the cache
- If no then it is a cache miss. Server then makes the request to the DB to get the required data. Fetched data is then written to cache for serving further requests and then the response is returned.

## 27-11-2026

### What are different caching types?

Caching can be implemented at different caching layers depending on where the data is stored and how applications access it.

#### Application Server Cache

- Caching is implemented at the application server level within the application or alongside application.
- Each application server carries its own copy of cached data
- The data is duplicated per application node hence it is difficult to maintain and update the data copies
  ![Application server cache request flow](../resources/caching-app-server.webp)

#### Distributed Cache

- Caching is implemented on different server nodes using the partitioning mechanism.
- The data is partioned amongst nodes. The data amongst all the nodes is disjoint
- Caching client or routing mechanism is used to identify the node for the requested key
  ![Distributed cache request flow](../resources/caching-distributed.webp)

#### Global Cache

- Caching is implemented as a common caching layer and is accessible by multiple application servers
- Maintains a single copy of the cached data
- Distributed cache and global cache may not be mutually exclusive. Both can be implemented together to serve the requests efficiently.
  ![Global cache request flow](../resources/caching-global.webp)

#### CDN (Content Delivery Network)

- CDN caches eligible content to geographically distributed edge servers, reducing latency and reducing requests to application origin server
- CDN caches static data such as JS, HTML, CSS, media files etc
  ![CDN request flow](../resources/caching-cdn.webp)

## 01-12-2026

### Cache Invalidation

Cache invalidation removes or updates cached entried when the underlying data changes or the cached value is outdated

- Cache invalidation is necessary to never serve the invalid or stale data
- Frequently used invalidation strategies include Time-to-live, event-driven invalidation, direct invalidation through application when the write to db is successful

### Cache Eviction

Cache eviction is a process of emptying or removing cached entries when more space is required to insert new entries

- Frequently used cache eviction policies are Least-Recently-Used, Least-Frequently-Used, First-In-First-Out
- Cache eviction only removes the cached entries and usually does not touch the primary source of data (i.e. Database)
