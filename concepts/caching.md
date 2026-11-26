# Caching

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
