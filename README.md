<img src="https://elytrium.net/src/img/elytrium.webp" alt="Elytrium" align="right">

# LimboAuth — Velocity 3.5.0 Compatibility Fork

> **This is an unofficial fork** of [Elytrium/LimboAuth](https://github.com/Elytrium/LimboAuth).  
> Original authors: **Elytrium** (https://elytrium.net/)  
> Original license: **GNU Affero General Public License v3 (AGPL-3.0)**  
> This fork is also distributed under the same **AGPL-3.0** license.

---

## What changed in this fork

**Problem:** LimboAuth 1.1.14 crashes on Velocity 3.5.0-SNAPSHOT with:

```
java.lang.NoSuchMethodError: 'boolean com.velocitypowered.proxy.util.ratelimit.Ratelimiter.attempt(java.net.InetAddress)'
    at net.elytrium.limboauth.handler.AuthSessionHandler.onChat(AuthSessionHandler.java:203)
```

**Root cause:** In Velocity 3.5.0, the `Ratelimiter` interface became generic (`Ratelimiter<T>`).
The method signature changed from `attempt(InetAddress)` → `attempt(Object)` at the bytecode level.
LimboAuth was compiled against the old non-generic API, causing a `NoSuchMethodError` at runtime.

**Fix — one line change** in `LimboAuth.java` line 140:

```java
// Before (Velocity ≤ 3.4.0):
public static final Ratelimiter<InetAddress> RATELIMITER = Ratelimiters.createWithMilliseconds(5000);

// After (Velocity 3.5.0+):
public static final Ratelimiter<Object> RATELIMITER = Ratelimiters.createWithMilliseconds(5000);
```

**Files modified:**
- `src/main/java/net/elytrium/limboauth/LimboAuth.java` — line 140: `Ratelimiter<InetAddress>` → `Ratelimiter<Object>`
- `gradle.properties` — updated `velocityVersion` to `3.5.0-SNAPSHOT`, `limboapiVersion` to `1.1.27-SNAPSHOT`

**Date of modification:** 2025-06-04

---

## Compatibility

| Component       | Version                        |
|----------------|-------------------------------|
| Velocity        | 3.5.0-SNAPSHOT (git-1b64a70a) |
| LimboAPI        | 1.1.27-SNAPSHOT               |
| LimboFilter     | 1.1.19+                       |
| Java            | 21                            |
| Minecraft       | 1.7.x – 1.21.11               |

---

## Installation

1. Download the compiled JAR from [Releases](../../releases)
2. Place it in your Velocity `plugins/` folder alongside `LimboAPI`
3. Remove any old `limboauth-*.jar`

---

## Building from source (AGPL requirement)

```bash
# Clone this fork
git clone https://github.com/YOUR_USERNAME/LimboAuth.git
cd LimboAuth

# Install Velocity 3.5.0-SNAPSHOT into local Maven
mvn install:install-file \
  -Dfile=velocity-3.5.0-SNAPSHOT.jar \
  -DgroupId=com.velocitypowered \
  -DartifactId=velocity-proxy \
  -Dversion=3.5.0-SNAPSHOT \
  -Dpackaging=jar

# Build
./gradlew shadowJar
# Output: build/libs/limboauth-*.jar
```

---

## Original project

All original functionality, documentation, and credits belong to **Elytrium**:

- GitHub: https://github.com/Elytrium/LimboAuth
- Website: https://elytrium.net/
- Discord: https://ely.su/discord
- Original README and documentation: see below

---

## Original README

Auth System built in virtual server (Limbo).  
[Описание и обсуждение на русском языке (spigotmc.ru)](https://spigotmc.ru/resources/limboapi-limboauth-limbofilter-virtualnye-servera-dlja-velocity.715/)

### See also

- [LimboFilter](https://github.com/Elytrium/LimboFilter) — Most powerful bot filtering solution for Minecraft proxies.
- [LimboAPI](https://github.com/Elytrium/LimboAPI) — Library for sending players to virtual servers (called limbo)

### Features

- Supports H2, MySQL, PostgreSQL databases
- Geyser/Floodgate support
- Hybrid (Floodgate/Online/Offline) mode support
- BCrypt password hashing
- AuthMe migration support
- Weak password blocking
- TOTP 2FA support
- UUID from database
- Highly customisable config
- MCEdit schematic world loading

### License

Copyright (C) 2021 - 2025 Elytrium

This program is free software: you can redistribute it and/or modify it under the terms of the
GNU Affero General Public License as published by the Free Software Foundation, either version 3
of the License, or (at your option) any later version.

See [LICENSE](LICENSE) for the full license text.
