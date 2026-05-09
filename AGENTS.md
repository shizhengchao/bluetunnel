# AGENTS.md

This file provides guidance to coding agents when working with code in this repository.

## 1. Critical Rules (MUST/NEVER)

**Enforced by Checkstyle** - violations will fail CI.

### Dependencies & Utilities

**FORBIDDEN imports** (use shaded versions - see Section 7):
```java
import com.google.common.*                              // → org.apache.fluss.shaded.guava.*
import com.fasterxml.jackson.*, org.codehaus.jackson.*  // → org.apache.fluss.shaded.jackson2.*
import io.netty.*                                       // → org.apache.fluss.shaded.netty4.*
import org.apache.arrow.*                               // → org.apache.fluss.shaded.arrow.*
import org.apache.zookeeper.*                           // → org.apache.fluss.shaded.zookeeper38.*
```

### Java Version Compatibility

**Source level: Java 8** — All code MUST compile with JDK 8. CI enforces this via `compile-on-jdk8`.

**Build requirement:** Java 11 is required to build the project, but all source code must remain Java 8 compatible.

**FORBIDDEN Java 9+ features:**
```java
// ❌ var keyword (Java 10)
var list = new ArrayList<>();  // → ✅ ArrayList<String> list = new ArrayList<>();

// ❌ List.of(), Map.of(), Set.of() (Java 9)
List.of("a", "b")              // → ✅ Arrays.asList("a", "b")
Map.of("k", "v")               // → ✅ Collections.singletonMap("k", "v")
Set.of("a", "b")               // → ✅ new HashSet<>(Arrays.asList("a", "b"))

// ❌ Optional.isEmpty() (Java 11)
optional.isEmpty()             // → ✅ !optional.isPresent()

// ❌ String.strip(), String.isBlank() (Java 11)
string.strip()                 // → ✅ string.trim()
string.isBlank()               // → ✅ string.trim().isEmpty()

// ❌ Stream.toList() (Java 16)
stream.toList()                // → ✅ stream.collect(Collectors.toList())

// ❌ Map.entry() (Java 9)
Map.entry("k", "v")            // → ✅ new AbstractMap.SimpleEntry<>("k", "v")

// ❌ InputStream.transferTo() (Java 9)
inputStream.transferTo(out)    // → ✅ IOUtils.copyBytes(inputStream, out)

// ❌ Switch expressions, text blocks, records, sealed classes, pattern matching
```

**FORBIDDEN language features:** Switch expressions (Java 12), text blocks (Java 13), records (Java 14), sealed classes (Java 17), pattern matching (Java 16+)

### Testing

**MANDATORY: Use AssertJ, NOT JUnit assertions:**
```java
// ❌ Assertions.assertEquals(expected, actual)
// ✅ assertThat(actual).isEqualTo(expected)

import static org.assertj.core.api.Assertions.assertThat;
import static org.assertj.core.api.Assertions.assertThatThrownBy;

assertThat(list).hasSize(3).contains("a", "b");
assertThatThrownBy(() -> doSomething()).isInstanceOf(IllegalArgumentException.class);
```

**NEVER use @Timeout on tests** - rely on global timeout

### Code Style

- **NEVER use star imports** (`import java.util.*;`) - set IDE threshold to 9999
- **NEVER have trailing whitespace** - run `./mvnw spotless:apply`
- **ALWAYS use Java-style arrays:** `String[] args` NOT `String args[]`
- **ALWAYS require braces:** `if (x) { doIt(); }` NOT `if (x) doIt();`
- **NEVER use TODO(username)** - use `TODO:` without username
- **NEVER use FIXME, XXX, or @author tags** - use git history

### Documentation

- **File size limit:** 3000 lines max
- **Javadoc REQUIRED:** All protected/public classes, interfaces, enums, methods

---

## 2. Build System

**Prerequisites:** Java 11, Maven 3.8.6+, Unix-like environment

### Build Commands

**Build:** `./mvnw clean install -DskipTests` (parallel: `-T 1C`); test: `./mvnw clean verify`
**Test specific:** `./mvnw verify -pl bluetunnel-server`; single test: `./mvnw test -Dtest=ConfigBuilderTest -pl bluetunnel-common`
**Format code:** `./mvnw spotless:apply` (google-java-format AOSP style; IntelliJ plugin v1.7.0.6 - DO NOT update)

---

## 3. Architecture

Bluetunnel is a distributed multi-tenant SQL gateway with a decoupled server-engine architecture. The server handles client connections while engines execute queries in isolated processes.

- 总架构图: ./docs/arc/01-overall-architecture.png
- Server核心服务: ./docs/arc/02-server-internal-services.png
- 执行流程: ./docs/arc/03-query-execution-flow.png
- 引擎启动: ./docs/arc/04-engine-launch-process.png
- 引擎共享: ./docs/arc/05-engine-sharing-levels.png
- SERVER vs. SERVER_LOCAL: ./docs/arc/06-server-local-vs-server.png
- 服务发现: ./docs/arc/07-zookeeper-service-discovery.png
- 前端协议: ./docs/arc/09-frontend-protocol-routing.png
- 引擎内部架构: ./docs/arc/10-engine-internal-architecture.png
- 鉴权和认证流程: ./docs/arc/11-authentication-flow.png

### Core Module Layout

- **bluetunnel-common** — Configuration (`BluetunnelConf`), service abstractions, shared interfaces
- **bluetunnel-server** — Main server: frontend services, session/operation management, engine launching, REST API, web UI
- **bluetunnel-ha** — High availability via ZooKeeper service discovery
- **bluetunnel-metrics** — Metrics collection (Prometheus, JSON, SLF4J sinks)
- **bluetunnel-rest-client** — Java REST client library
- **bluetunnel-zookeeper** — Embedded ZooKeeper support
- **bluetunnel-util** — Utility libraries

### Engine Implementations (engines/)

Each engine is an independent module that runs in its own process:

- **bluetunnel-spark-sql-engine** — Spark SQL engine (primary, most mature)
- **bluetunnel-flink-sql-engine** — Flink SQL engine
- **bluetunnel-trino-engine** — Trino engine
- **bluetunnel-hive-sql-engine** — Hive engine
- **bluetunnel-jdbc-engine** — Generic JDBC engine (ClickHouse, Doris, MySQL, etc.)
- **bluetunnel-chat-engine** — AI chat engine

### Frontend Services (Protocols)

Bluetunnel supports multiple client protocols, each implemented as a frontend service in `bluetunnel-server`:

- **BluetunnelTBinaryFrontendService** — Thrift binary (HiveServer2 JDBC/Beeline)
- **BluetunnelTHttpFrontendService** — Thrift over HTTP
- **BluetunnelRestFrontendService** — REST API (JSON/HTTP)
- **BluetunnelMySQLFrontendService** — MySQL wire protocol
- **BluetunnelTrinoFrontendService** — Trino-compatible protocol

All frontends delegate to the same `BluetunnelBackendService` → `BluetunnelSessionManager` → `BluetunnelOperationManager` chain.

### Engine Sharing Levels

Engines are shared based on `bluetunnel.engine.share.level`:

1. **CONNECTION** — One engine per connection
2. **USER** — One engine per user (default)
3. **GROUP** — One engine per user group
4. **SERVER_LOCAL** — Shared across all sessions on one server
5. **SERVER** — Shared across all server instances

### Key Abstractions

- **AbstractFrontendService** — Base for all protocol frontends
- **AbstractBackendService** — Unified backend API
- **EngimeManagment** — Manages engine lifecycle and lookup by sharing level
- **ProcBuilder** — Trait for building/launching engine processes (each engine implements this)
- **BluetunnelDefaultConf** — Central configuration loaded from `bluetunnel-defaults.yaml`, env vars, and system properties

---

## 4. Configuration Architecture
请参考 https://github.com/apache/fluss/tree/main/fluss-common/src/main/java/org/apache/fluss/config 的实现，将配置类 Configuration 移植到当前项目

- `conf/bluetunnel-defaults.yaml.template` — Main config template with all options
- `conf/bluetunnel-env.sh.template` — Environment variables
- `Configuration` in `bluetunnel-common` is the programmatic entry point for all config

### 4.1 Architecture Overview

The configuration system follows a **type-safe declarative model** with four layers:

```
┌────────────────────────────────────────────────────────────────────────┐
│  bluetunnel-defaults.yaml  ──→  GlobalConfiguration.loadConfiguration()│  (1) Loading
│  Properties    ──→  ConfigurationUtils.createConfiguration()           │
└──────────────────┬─────────────────────────────────────────────────────┘
                   ▼
┌──────────────────────────────────────────────────────────┐
│  Configuration  (HashMap<String, Object> confData)        │  (2) Storage
│  implements ReadableConfig, Serializable                  │
└──────────────────┬───────────────────────────────────────┘
                   ▼
┌──────────────────────────────────────────────────────────┐
│  ConfigOption<T>  (key, clazz, defaultValue, fallbackKeys)│  (3) Metadata
│  Built via ConfigBuilder → TypedConfigOptionBuilder       │
└──────────────────┬───────────────────────────────────────┘
                   ▼
┌──────────────────────────────────────────────────────────┐
│  ConfigurationUtils.convertValue(rawValue, clazz)         │  (4) Type Conversion
│  ConfigurationUtils.convertToList(rawValue, atomicClass)  │
└──────────────────────────────────────────────────────────┘
```

### 4.2 Core Classes

#### ConfigBuilder (Entry Point — Fluent Builder)

Defines `ConfigOption` instances via method chaining. Two-level builder pattern:

```java
ConfigBuilder.key("client.timeout")     // Level 1: key definition
    .durationType()                      // Level 2: type selection → TypedConfigOptionBuilder<T>
    .defaultValue(Duration.ofSeconds(30))
    .withDescription("...");
```

**Supported type selectors** → create `TypedConfigOptionBuilder<T>`:
| Method | T type |
|---|---|
| `booleanType()` | `Boolean` |
| `intType()` | `Integer` |
| `longType()` | `Long` |
| `floatType()` | `Float` |
| `doubleType()` | `Double` |
| `stringType()` | `String` |
| `durationType()` | `Duration` |
| `memoryType()` | `MemorySize` |
| `passwordType()` | `Password` |
| `enumType(Class<T>)` | `T extends Enum<T>` |
| `mapType()` | `Map<String, String>` |

**Terminal operations on `TypedConfigOptionBuilder<T>`:**
- `defaultValue(T value)` → `ConfigOption<T>`
- `noDefaultValue()` → `ConfigOption<T>` (default is null)

**List variant:** Call `.asList()` on `TypedConfigOptionBuilder<E>` to get `ListConfigOptionBuilder<E>`:
- `defaultValues(E... values)` → `ConfigOption<List<E>>`
- `noDefaultValue()` → `ConfigOption<List<E>>`

**Reference:** `ConfigBuilder.java:75-244`

#### ConfigOption<T> (Immutable Metadata Descriptor)

An **immutable** value object describing one configuration parameter:

| Field | Description |
|---|---|
| `key: String` | The config key (e.g., `"client.timeout"`) |
| `clazz: Class<?>` | Value type class (atomic or `Map`) |
| `defaultValue: T` | Default value, or null if `noDefaultValue()` |
| `description: String` | Documentation text |
| `fallbackKeys: FallbackKey[]` | Deprecated/fallback keys, checked in order |
| `isList: boolean` | Whether this is a `List<E>` option |

**Post-creation modifiers** (return new `ConfigOption`, original unchanged):
- `.withFallbackKeys(String... keys)` — alternative keys, **prioritized** over existing keys
- `.withDeprecatedKeys(String... keys)` — deprecated keys, **de-prioritized** after existing keys
- `.withDescription(String desc)` — add/replace description

**Key lookup priority:** `current key` → `fallback keys (in order)` → `deprecated keys (in order)`

**Reference:** `ConfigOption.java:44-270`

#### FallbackKey (Alternative Key Descriptor)

Wraps an alternative config key with a `deprecated` flag:
- `FallbackKey.createFallbackKey(key)` — non-deprecated fallback
- `FallbackKey.createDeprecatedKey(key)` — deprecated key (logs `WARN`)

When `Configuration.getRawValueFromOption()` hits a fallback key:
- **Deprecated** → `LOG.warn("Config uses deprecated configuration key '{}'...")`
- **Fallback** → `LOG.info("Config uses fallback configuration key '{}'...")`

**Reference:** `FallbackKey.java:21-77`

#### Configuration (Key-Value Store + Read/Write API)

Core configuration container, implements `ReadableConfig` and `Serializable`:
- **Internal storage:** `HashMap<String, Object> confData` — values stored as raw `Object` (not typed)
- **Thread safety:** All read/write ops are `synchronized(confData)`
- **Construction:** `new Configuration()`, `new Configuration(other)`, `Configuration.fromMap(Map)`

**Read path (via ConfigOption — type-safe):**
```java
conf.get(option)           // raw → typed conversion, fallback to option.defaultValue()
conf.getOptional(option)   // raw → typed conversion, Optional.empty() if missing
conf.getString(option)     // type-specific shortcut
conf.getInt(option)        // type-specific shortcut
```

**Write path:**
```java
conf.set(option, value)    // type-safe write via ConfigOption key
conf.setString(key, value) // raw string write
conf.setInt(key, value)    // raw int write
```

**Internal read flow (`getRawValueFromOption`):**
1. Look up `configOption.key()` in `confData`
2. If not found, iterate `configOption.fallbackKeys()` in order
3. First hit returns (with logging if deprecated)
4. No hit → `Optional.empty()`

**Type conversion** (via `ConfigurationUtils`):
- `get()` / `getOptional()` call `ConfigurationUtils.convertValue(rawValue, clazz)` or `convertToList(rawValue, clazz)`
- Conversion is **bidirectional** — stored as `Object`, parsed back to target type on read
- Supported: `Integer`, `Long`, `Boolean`, `Float`, `Double`, `String`, `Password`, `Enum`, `Duration`, `MemorySize`, `Map<String,String>`, `List<E>`

**Other operations:** `contains(option)`, `removeConfig(option)`, `keySet()`, `toMap()`, `addAll(other)`

**Reference:** `Configuration.java:48-750`

#### ReadableConfig (Read Interface)

Minimal read interface for dependency inversion:
```java
public interface ReadableConfig {
    <T> T get(ConfigOption<T> option);            // returns default if missing
    <T> Optional<T> getOptional(ConfigOption<T> option);  // empty if missing
}
```
Allows consuming code to depend on the interface rather than `Configuration` concrete class.

**Reference:** `ReadableConfig.java:31-54`

### 4.3 Value Types

#### MemorySize (Byte Size with Units)

Immutable byte count with parsing/formatting. Supports binary (IEC) units:

| Unit | Aliases | Multiplier |
|---|---|---|
| BYTES | `b`, `bytes` | 1 |
| KILO_BYTES | `k`, `kb`, `kibibytes` | 1024 |
| MEGA_BYTES | `m`, `mb`, `mebibytes` | 1024² |
| GIGA_BYTES | `g`, `gb`, `gibibytes` | 1024³ |
| TERA_BYTES | `t`, `tb`, `tebibytes` | 1024⁴ |

Usage: `MemorySize.parse("256mb")`, `MemorySize.ofMebiBytes(256)`, `size.getBytes()`

**Reference:** `MemorySize.java:48-417`

#### Password (Sensitive Value Wrapper)

Wraps a password string. `toString()` returns `"******"` to prevent accidental logging exposure. Access real value via `password.value()`.

**Reference:** `Password.java:23-71`

#### AutoPartitionTimeUnit

Enum: `HOUR`, `DAY`, `MONTH`, `QUARTER`, `YEAR` — controls auto-partition granularity.

**Reference:** `AutoPartitionTimeUnit.java:28-34`

#### StatisticsColumnsConfig

Three-mode configuration for column-level statistics collection:
- `DISABLED` — not configured
- `ALL` — `*` wildcard
- `SPECIFIED` — explicit column list

**Reference:** `StatisticsColumnsConfig.java:40-127`

### 4.4 Configuration Loading

#### GlobalConfiguration (YAML Loader)

Loads config from `conf/bluetunnel-defaults.yaml` (simple key: value format, `#` comments):

```java
Configuration conf = GlobalConfiguration.loadConfiguration(configDir, dynamicProperties);
```

**Loading priority:**
1. Check `dynamicProperties` for `configFile` key → use specified file
2. Fall back to `{defaultConfigDir}/bluetunnel-defaults.yaml`
3. Merge `dynamicProperties` on top of loaded config (overrides)

**YAML format** (simplified — not full YAML spec):
```yaml
# This is a comment
zookeeper.address: localhost:2181
tablet-server.id: 1
```

**Reference:** `GlobalConfiguration.java:43-205`

### 4.5 Config Options Registry (ConfigOptions)

`ConfigOptions` is a **static constants class** containing all known `ConfigOption` definitions as `public static final` fields. Organized by category:

| Category | Key Prefix | Example Options |
|---|---|---|
| Cluster | `default.*`, `remote.*`, `bind.*` | `default.bucket.number`, `remote.data.dir` |
| Coordinator | `coordinator.*` | `coordinator.producer-offsets.ttl` |
| Tablet Server | `tablet-server.*`, `server.*` | `tablet-server.id`, `server.io-pool.size` |
| ZooKeeper | `zookeeper.*` | `zookeeper.address`, `zookeeper.client.session-timeout` |
| Log | `log.*` | `log.segment.file-size`, `log.replica.max-lag-time` |
| Remote Log | `remote.log.*` | `remote.log.task-interval-duration` |
| Netty | `netty.*` | `netty.server.num-network-threads` |
| Client | `client.*` | `client.writer.batch-size`, `client.request-timeout` |
| Table | `table.*` | `table.replication.factor`, `table.log.ttl` |
| KV (RocksDB) | `kv.*` | `kv.snapshot.interval`, `kv.rocksdb.writebuffer.size` |
| Metrics | `metrics.*` | `metrics.reporters`, `metrics.reporter.prometheus.port` |
| DataLake | `datalake.*`, `lake.*` | `datalake.format`, `lake.tiering.auto-expire-snapshot` |
| Kafka | `kafka.*` | `kafka.enabled`, `kafka.listener.names` |

**Lazy registry:** `ConfigOptionsHolder` inner class uses reflection to build `Map<String, ConfigOption<?>>` on first access. Lookup via `ConfigOptions.getConfigOption(key)`.

**Reference:** `ConfigOptions.java:55-2152`

### 4.6 Helper & Utility Classes

#### FlussConfigUtils

Categorizes options by prefix and provides validation:
- `TABLE_OPTIONS` — all options with `"table."` prefix (reflection-based extraction)
- `CLIENT_OPTIONS` — all options with `"client."` prefix
- `ALTERABLE_TABLE_OPTIONS` — options that can be changed after table creation (currently: `table.datalake.enabled`, `table.datalake.freshness`, `table.log.tiered.local-segments`)
- `validateCoordinatorConfigs(conf)` / `validateTabletConfigs(conf)` — startup validation

**Reference:** `FlussConfigUtils.java:34-226`

#### TableConfig

Facade for reading table-level options from a `Configuration`:
```java
TableConfig tableConfig = new TableConfig(conf);
tableConfig.getLogFormat();        // → LogFormat
tableConfig.getKvFormat();         // → KvFormat
tableConfig.getLogTTLMs();         // → long
tableConfig.isDataLakeEnabled();   // → boolean
tableConfig.getAutoPartitionStrategy(); // → AutoPartitionStrategy
```

**Reference:** `TableConfig.java:42-187`

#### StatisticsConfigUtils

Validates `table.statistics.columns` at CREATE TABLE time:
- `"*"` → all supported columns
- `"col1,col2"` → specific columns, validates existence and type compatibility

**Reference:** `StatisticsConfigUtils.java:38-125`

#### ConfigurationUtils

Bidirectional type conversion engine. Key method:
```java
static <T> T convertValue(Object rawValue, Class<?> clazz)
```
Supports: `Integer`↔String, `Long`↔String, `Boolean`↔String, `Float`↔String, `Double`↔String, `String`, `Password`↔String, `Enum`↔String, `Duration`↔String, `MemorySize`↔String, `Map<String,String>`↔String, `List<E>`↔String

**List parsing:** `StructuredOptionsSplitter.splitEscaped(str, ',')` — supports single/double quoted values with escape.

**Reference:** `ConfigurationUtils.java:40-281`

### 4.7 Data Flow: From YAML to Typed Value

```
bluetunnel-defaults.yaml
  "client.writer.batch-size: 2mb"
        │
        ▼  GlobalConfiguration.loadYAMLResource()
Configuration.confData = {"client.writer.batch-size" → "2mb"}   // stored as String
        │
        ▼  conf.get(ConfigOptions.CLIENT_WRITER_BATCH_SIZE)
getRawValueFromOption(option)
  → "2mb" found at key "client.writer.batch-size"
        │
        ▼  ConfigurationUtils.convertValue("2mb", MemorySize.class)
MemorySize.parse("2mb")
  → MemorySize(2 * 1024 * 1024 = 2097152 bytes)
        │
        ▼  returned as ConfigOption<MemorySize> type-safe value
```

### 4.8 Adding a New Config Option

1. Add static field to `ConfigOptions.java`:
```java
public static final ConfigOption<Duration> MY_NEW_TIMEOUT =
    key("my.new.timeout")
        .durationType()
        .defaultValue(Duration.ofSeconds(60))
        .withDescription("Description of the new option.");
```

2. If it replaces an old key, chain `.withDeprecatedKeys("old.key.name")`.

3. If it's a table option (`table.*` prefix), it auto-appears in `FlussConfigUtils.TABLE_OPTIONS`.

4. If it's alterable after table creation, add its key to `ALTERABLE_TABLE_OPTIONS` in `FlussConfigUtils`.

5. If it needs validation, add to `FlussConfigUtils.validateServerConfigs()` or `StatisticsConfigUtils`.

6. Config documentation is auto-generated via `fluss-docgen` module from `ConfigOption` metadata.

---

## 5. Git & Pull Request Workflow

### New-branch Management

**ALWAYS create a new branch from main for development, NEVER push code except to your own branch.**

Verify fork remote exists:
```bash
git remote -v
# Should show: https://github.com/shizhengchao/bluetunnel.git 
```

If fork remote doesn't exist:
```bash

# manually
git remote add origin https://github.com/shizhengchao/bluetunnel.git 
```

### Commit Guidelines

**Commit message format:**
```
[component] Brief description (under 70 chars)

Detailed explanation of changes and motivation.
```

**Component tags:** `[engine]`, `[server]`, `[rpc]`, `[flink]`, `[spark]`, `[docs]`, `[build]`, `[test]`

### Pre-Push Self-Review

Before pushing, conduct thorough self-review:

1. **Review full diff:** `git diff main...HEAD` - verify only intentional changes
2. **Check code style:** `./mvnw spotless:check`
3. **Run tests:** `./mvnw verify -pl <affected-modules>`
4. **Verify Checkstyle:** Check no forbidden imports, AssertJ usage, MapUtils, etc.
5. **Audit security:** No secrets, credentials, or sensitive data committed

### Creating Pull Request

**Rebase onto main:**
```bash
git fetch upstream main
git rebase upstream/main
```

**Push to you branch:**
```bash
git push -u origin <branch-name>
```

**Create PR:**
```bash
gh pr create --web --title "[component] Brief title (under 70 chars)"
```

The `--web` flag opens browser for final review before submission.

**PR description template:**
```markdown
## Summary
- Bullet point summary of changes
- Fixes issue #XXX (if applicable)

## Test Plan
- How changes were tested
- Affected modules/tests run

🤖 AI-assisted changes - reviewed by human developer
```

---

## 6. AI Agent Boundaries

### Ask Before Acting

**Large-scale changes requiring approval:**
- Cross-module refactoring affecting 5+ files
- New dependencies with broad impact
- Database schema or migration changes
- Changes to build system or CI pipeline
- Destructive operations (delete branches, force-push, reset --hard)

### Never Do (Without Explicit Permission)

**Prohibited actions:**
- ❌ Commit secrets, credentials, API keys, or tokens
- ❌ Force-push to shared branches (main, release branches)
- ❌ Execute destructive git operations (`reset --hard`, `clean -fdx`, `branch -D`)
- ❌ Modify generated files when code generation workflows exist
- ❌ Skip pre-commit hooks (`--no-verify`) without explicit request
- ❌ Add dependencies without discussing compatibility/licensing
- ❌ Disable Checkstyle/Spotless rules to make code pass

### Safe to Do (Within Scope)

**Encouraged autonomous actions:**
- ✅ Read any file in the repository
- ✅ Run tests and build commands
- ✅ Format code with `./mvnw spotless:apply`
- ✅ Fix Checkstyle violations following Section 1 rules
- ✅ Create feature branches in your fork
- ✅ Commit changes with proper attribution
- ✅ Push to your branch and create PRs

### Verification Requirements

**Before committing code:**
1. All tests pass: `./mvnw verify`
2. Code formatted: `./mvnw spotless:check`
3. No Checkstyle violations
4. License headers present: `./mvnw validate`
5. Self-review completed (Section 12)

**When in doubt:** Ask the user before proceeding with potentially destructive or far-reaching changes.

---