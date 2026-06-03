# Changelog — Velocity 3.5.0 Compatibility Fork

## 2025-06-04 — Velocity 3.5.0 patch

### Changed
- `LimboAuth.java:140` — `Ratelimiter<InetAddress>` → `Ratelimiter<Object>`
- `gradle.properties` — `velocityVersion` 3.4.0-SNAPSHOT → 3.5.0-SNAPSHOT
- `gradle.properties` — `limboapiVersion` 1.1.26 → 1.1.27-SNAPSHOT

### Why
Velocity 3.5.0-SNAPSHOT changed the `Ratelimiter` interface from a concrete typed interface
to a generic `Ratelimiter<T>`. At the JVM bytecode level, the `attempt` method descriptor
changed from `(Ljava/net/InetAddress;)Z` to `(Ljava/lang/Object;)Z`.

The old compiled code contained a callsite with descriptor `(Ljava/net/InetAddress;)Z`,
which the JVM could not resolve against the new Velocity, resulting in `NoSuchMethodError`.

The fix recompiles against the new generic API. Since `InetAddress extends Object`,
all existing call sites (passing `InetAddress` values) remain fully correct.
