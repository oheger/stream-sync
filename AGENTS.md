# Stream Sync

Single sbt project (Scala 3.10.1, sbt 2.1.4, JDK 21 in CI). `README.adoc` is the full user manual and CLI option reference.

## Build and verification
- `sbt test` runs unit tests; `sbt "IntegrationTest/test"` (alias `ITest / test`) runs integration tests. CI runs both as separate jobs on JDK 21.
- Focused runs: `sbt "testOnly com.github.sync.SyncTypesSpec"`, `sbt "IntegrationTest/testOnly com.github.sync.cli.LocalSyncSpec"`.
- `sbt assembly` builds the fat jar (`target/out/jvm/scala-3.10.1/stream-sync/stream-sync-assembly-<version>.jar`, main class `com.github.sync.cli.Sync`) via sbt-assembly.
- JDK 25 is supported without extra JVM flags thanks to the explicit ByteBuddy 1.18.17 test dependencies in `build.sbt` (Mockito otherwise pulls an older ByteBuddy that rejects Java 25).
- `-new-syntax` and `-Werror` are set in `build.sbt`: Scala 3 new control syntax is required, and any warning fails compilation.
- New `.scala`/`.sbt`/`.conf` files carry the Apache 2.0 copyright header (`Copyright 2018-2026 The Developers Team`) used across all sources.

## Layout and wiring
- Source roots: `src/main/scala`, `src/test/scala`, `src/integrationTest/scala` (custom `integrationTest` config extending `Test`, with `parallelExecution := false`).
- Three CLI mains: `com.github.sync.cli.Sync`, `com.github.sync.cli.credentials.Credentials`, `com.github.sync.cli.oauth.OAuth`. Only `Sync` is the assembly main class; invoke the others via `java -cp <assembly jar> <main>`.
- Flow: `cli` parses options with `scli` and assembles the Pekko graph; `protocol` backends (local, webdav, onedrive, gdrive, built on `cloud-files`) emit ordered element sources; `stream` GraphStages produce `SyncOperation`s and a second flow applies them. `auth` holds the encrypted credential store and OAuth IDP storage; `log` handles operation/state serialization. Classic and typed `ActorSystem`s are bridged via `toTyped`/`toClassic`.
- `scli` is a Scala 2.13 artifact forced onto Scala 3 via `CrossVersion.for3Use2_13`; `Resolver.mavenLocal` is also configured.

## Testing conventions
- ScalaTest `AnyFlatSpec` + `Matchers` with blocking `AsyncTestHelper.futureResult` (3s default; 10s in `BaseSyncSpec`), not `AsyncFlatSpec`.
- Integration tests need no external services: `WireMockSupport` runs a dynamic-port WireMock rooted at `src/integrationTest/resources` (`__files` holds stub bodies), `OAuthMockSupport` mocks an IDP token endpoint, and `CredentialsSupport` creates temporary encrypted credential stores.
- `BaseSyncSpec` drives full CLI sync processes; `runSyncAndCaptureLogs` depends on global async Log4j2 (`log4j2.contextSelector=AsyncLoggerContextSelector`) and polls a 200ms idle timeout before `Configurator.reconfigure()`.
