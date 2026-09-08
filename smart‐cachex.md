`smart-cachex` is a small, dependency-free in-memory cache for Node.js applications. It combines:

- **TTL expiration:** entries become unavailable after a configured time.
- **LRU eviction:** when the cache is full, the least recently used entry is removed.
- **Bounded memory:** `maxSize` prevents unbounded growth.

The cache is process-local. It is a performance optimization, not a database or a shared source of truth.

## Requirements

- Node.js 18 or newer

## Installation

```sh
npm install smart-cachex
```

## Quick Start

```js
const TinyCache = require('smart-cachex');

const cache = new TinyCache({
	maxSize: 1000,
	ttl: 60_000 // 60 seconds
});

cache.set('user:42', { id: 42, name: 'Ada' });

const user = cache.get('user:42');
if (user) {
	console.log(user.name);
}
```

The package also exposes a named export:

```js
const { TinyCache } = require('smart-cachex');
```

TypeScript can use the default export:

```ts
import TinyCache from 'smart-cachex';

const cache = new TinyCache<string, number>({ maxSize: 100, ttl: 30_000 });
cache.set('attempts', 1);
```

## Configuration

```js
const cache = new TinyCache({
	maxSize: 500, // Positive integer; defaults to Infinity
	ttl: 5 * 60_000 // Milliseconds; 0 disables expiration
});
```

`maxSize` limits the number of entries. `ttl` controls how long entries remain valid. Replacing an existing key starts its TTL again. Expired entries are removed lazily during reads, writes, and metadata operations.

The optional `now` function is useful for deterministic tests:

```js
let currentTime = 0;
const cache = new TinyCache({ ttl: 1000, now: () => currentTime });

cache.set('token', 'value');
currentTime += 1000;
cache.get('token'); // undefined
```

## API

### `new TinyCache(options?)`

Creates a cache. Invalid values such as a negative TTL, zero `maxSize`, or a non-function `now` option throw an error.

### `set(key, value)`

Stores a value and returns the cache instance for chaining. A write makes the key the most recently used entry.

```js
cache.set('a', 1).set('b', 2);
```

### `get(key)`

Returns a non-expired value, or `undefined` when the key is missing or expired. A successful `get` makes the key most recently used.

### `has(key)`

Returns `true` when a non-expired value exists. Checking a key does not change its LRU position.

### `delete(key)`

Removes one key and returns `true` when an entry was removed.

### `clear()`

Removes every entry from the cache.

### `size`

Returns the number of non-expired entries. Expired entries are cleaned up before the count is returned.

### `keys()`

Returns keys ordered from least recently used to most recently used. Expired entries are excluded.

### `removeExpired()`

Removes currently expired entries. This is useful when an application wants to perform explicit cleanup, although normal operations already clean up lazily.

## Common Use Cases

### Cache an upstream API response

```js
const responseCache = new TinyCache({ maxSize: 500, ttl: 30_000 });

async function getProduct(id) {
	const key = `product:${id}`;
	const cached = responseCache.get(key);
	if (cached !== undefined) {
		return cached;
	}

	const response = await fetch(`https://api.example.com/products/${id}`);
	if (!response.ok) {
		throw new Error(`Product request failed: ${response.status}`);
	}

	const product = await response.json();
	responseCache.set(key, product);
	return product;
}
```

Use a short TTL when freshness matters. Treat upstream failures separately; do not cache failed responses unless that behavior is intentional.

### Reduce repeated configuration or feature-flag reads

```js
const configCache = new TinyCache({ maxSize: 100, ttl: 10_000 });

function getConfig(name, loadConfig) {
	const cached = configCache.get(name);
	if (cached !== undefined) {
		return cached;
	}

	const value = loadConfig(name);
	configCache.set(name, value);
	return value;
}
```

### Cache expensive computation

```js
const resultCache = new TinyCache({ maxSize: 200, ttl: 60_000 });

function calculateReport(input) {
	const key = JSON.stringify(input);
	const cached = resultCache.get(key);
	if (cached !== undefined) {
		return cached;
	}

	const result = expensiveCalculation(input);
	resultCache.set(key, result);
	return result;
}
```

Keys should be stable and compact. Avoid putting secrets or very large serialized objects into keys.

## Global Impact and Tradeoffs

Adding an in-memory cache can affect an application beyond one function:

| Area | Benefit | Risk or responsibility |
| --- | --- | --- |
| Latency | Fewer database, API, or computation calls | Cached data can be stale until its TTL expires |
| Throughput | Less work for dependent services | A cache miss still reaches the dependency |
| Cost | Fewer paid API calls and database queries | Each application process holds its own copy |
| Memory | `maxSize` provides a predictable entry limit | Large values can still consume significant memory |
| Availability | Temporary dependency issues may have less impact for cache hits | A process restart removes all entries |
| Scaling | Very simple to add to one Node.js process | Multiple replicas do not share entries or invalidations |
| Correctness | Useful for immutable or short-lived data | It must never replace durable storage or authorization checks |

## Production Guidance

- Keep the database or upstream service as the source of truth.
- Choose a TTL based on how stale the data is allowed to be.
- Set `maxSize` based on measured memory usage, not only request volume.
- Use namespaced keys such as `user:42` or `product:123` to avoid collisions.
- Include tenant or permission scope in keys when data is tenant-specific.
- Never cache secrets, passwords, access tokens, or sensitive data unless the security and memory implications are understood.
- Do not assume a cache hit is available after a process restart or deployment.
- For multiple application replicas, use a shared cache such as Redis when consistent cross-instance behavior is required.
- Consider request coalescing separately if many concurrent misses can overload an upstream service; this package does not deduplicate in-flight requests.
- Monitor cache hit rate, miss rate, eviction count, and dependency latency at the application level.

## Limitations

- Data is lost when the Node.js process exits.
- The cache is not shared between worker processes, containers, or servers.
- There is no persistence, serialization, refresh callback, or background timer.
- `get()` returns `undefined` for both a missing key and a stored `undefined` value; use `has()` when that distinction matters.
- Expiration is lazy. An expired entry may remain internally until the next cache operation, but it is excluded from normal reads and metadata results.

## Development

```sh
npm test
npm run pack:check
```

The package has no runtime dependencies and includes TypeScript declarations in `index.d.ts`.