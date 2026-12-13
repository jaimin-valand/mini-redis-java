# Mini Redis - Java

[![CI](https://github.com/jaimin-valand/mini-redis-java/actions/workflows/ci.yml/badge.svg)](https://github.com/jaimin-valand/mini-redis-java/actions/workflows/ci.yml)

> A Redis-inspired in-memory data server built from first principles in Java 21, with RESP2-style networking, concurrent clients, TTL expiry, lists and append-only persistence.

Mini Redis is a systems-engineering project focused on understanding how a networked key-value server works internally. It implements the protocol boundary, command execution, concurrent storage, expiration and recovery path instead of delegating those responsibilities to an existing Redis server or application framework.

## What this project demonstrates

- TCP server and client-session lifecycle
- RESP2-style request parsing and response encoding
- command dispatch and typed datastore operations
- concurrent access using ConcurrentHashMap and per-key synchronization
- monotonic TTL handling
- append-only persistence and command replay
- graceful shutdown
- deterministic unit tests and dependency-free smoke tests
- Maven and direct javac build paths
- GitHub Actions CI

## Architecture

    TCP client
        |
        v
    ServerSocket
        |
        v
    Client worker
        |
        v
    RESP Decoder
        |
        v
    Command Dispatcher
       /        \
      v          v
 RedisStore     AOF
   |   |
   |   +--> TTL cleaner
   |
   +--> strings / lists
        |
        v
    RESP Encoder
        |
        v
    TCP client

## Supported commands

| Command | Purpose |
|---|---|
| PING | Connectivity check |
| ECHO | Return a message |
| SET | Store a string |
| GET | Read a string |
| DEL | Delete keys |
| EXISTS | Check key existence |
| INCR / DECR | Atomic integer mutation |
| EXPIRE | Set a TTL |
| TTL | Inspect remaining TTL |
| LPUSH / RPUSH | Add list elements |
| LPOP / RPOP | Remove list elements |
| LRANGE | Read a list range |
| DBSIZE | Count live keys |

## Key engineering decisions

### Protocol isolation

RESP decoding and encoding live in their own package. Command logic does not know about sockets or byte framing.

### Per-key concurrency

Read-modify-write operations synchronise on the affected key instead of putting one global lock around the entire datastore. This keeps the consistency boundary small while allowing unrelated keys to progress independently.

### Monotonic expiration

TTL deadlines use System.nanoTime() rather than wall-clock time. System clock adjustments therefore do not unexpectedly extend or shorten a key's lifetime.

### Command-based persistence

The append-only file stores RESP-encoded commands. Recovery replays those commands through the same command dispatcher used by live clients. This avoids coupling recovery to internal Java object representation.

### Bounded protocol input

The RESP decoder limits array length, line length and bulk-string size to prevent unbounded memory allocation from malformed input.

## Quick start

### Requirements

- Java 21 or newer
- Maven 3.9+ for the full test workflow
- Bash for the dependency-free smoke test
- redis-cli is optional and only used as a convenient client

### Build and test

    git clone https://github.com/jaimin-valand/mini-redis-java.git
    cd mini-redis-java
    mvn -B test

### Build without Maven

    rm -rf out
    mkdir out
    javac --release 21 -d out $(find src/main/java -name '*.java')

### Start the server

    java -cp out com.jaimin.redis.server.RedisServer

Default port: 6380.

### Connect with redis-cli

    redis-cli -p 6380 PING
    redis-cli -p 6380 SET name Jaimin
    redis-cli -p 6380 GET name

Example response:

    PONG
    OK
    Jaimin

## Configuration

| Setting | System property | Environment variable | Default |
|---|---|---|---|
| Port | redis.port | REDIS_PORT | 6380 |
| Worker threads | redis.workers | REDIS_WORKERS | 32 |
| AOF path | redis.aof | REDIS_AOF | data/appendonly.aof |
| AOF enabled | redis.aof.enabled | REDIS_AOF_ENABLED | true |

Example:

    REDIS_PORT=6380 REDIS_WORKERS=16 REDIS_AOF_ENABLED=true java -cp out com.jaimin.redis.server.RedisServer

## Persistence and recovery

Mutating commands are appended to data/appendonly.aof when AOF is enabled.

On restart:

    AOF -> RESP decoder -> command dispatcher -> datastore

The replay path deliberately uses normal command semantics so the recovery mechanism stays close to the live execution path.

Important limitation: the implementation flushes AOF writes but does not fsync every command. A sudden process or machine failure can therefore lose the most recently buffered data.

## Testing

Run the JUnit suite:

    mvn -B test

Run the dependency-free smoke test:

    bash run-smoke-test.sh

The smoke test compiles production sources directly with javac and exercises PING, SET, INCR, LPUSH and LRANGE without Maven or external runtime dependencies.

GitHub Actions performs both the Maven test suite and a direct javac compilation on every push and pull request.

## Project structure

    mini-redis-java/
    ├── .github/workflows/ci.yml
    ├── docs/architecture.md
    ├── examples/session.txt
    ├── src/main/java/com/jaimin/redis/
    │   ├── command/
    │   ├── protocol/
    │   ├── server/
    │   └── store/
    ├── src/test/java/com/jaimin/redis/
    ├── pom.xml
    ├── run-smoke-test.sh
    ├── LICENSE
    └── README.md

## Scope

This is intentionally not a production Redis replacement. The educational implementation currently omits clustering, replication, TLS, ACLs, RESP3, Lua, transactions and advanced eviction policies.

Those omissions keep the core server small enough to read, reason about and extend.

## Roadmap

- [x] RESP2-style request/response framing
- [x] Concurrent TCP clients
- [x] String values
- [x] List values
- [x] TTL and lazy/background expiry
- [x] AOF persistence and replay
- [x] Graceful shutdown
- [x] Unit tests
- [x] Dependency-free smoke test
- [x] GitHub Actions CI
- [ ] Sorted sets
- [ ] Pub/Sub
- [ ] MULTI / EXEC transactions
- [ ] RDB-style snapshots
- [ ] Metrics endpoint
- [ ] Benchmark suite

## Portfolio relevance

This project is useful as evidence of practical systems engineering because the implementation crosses several layers:

1. Network programming - TCP sockets and client sessions.
2. Protocol engineering - RESP framing and validation.
3. Data structures - concurrent key/value and list storage.
4. Concurrency - bounded worker pools and per-key coordination.
5. Reliability - TTL cleanup, graceful shutdown and persistence replay.
6. Testing - unit tests, smoke tests and CI.

## Licence

MIT. See LICENSE.
