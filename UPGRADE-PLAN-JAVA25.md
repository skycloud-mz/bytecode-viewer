# Bytecode Viewer — Java 8 → Java 25 Upgrade Plan

> **Scope**: Planning only. This document is an analysis of the upgrade path for `Bytecode-Viewer` (`pom.xml` version 2.13.2). No source or build changes are performed here.
>
> **Artifact analyzed**: `pom.xml` (Maven single-module project), `VERSION`, `README.md`, selected source files (SecurityManager, URLClassLoader, ScriptEngine, `com.sun.tools.javap`, reflection hacks).

---

## 0. Executive Summary

| Item | Current | Target |
|---|---|---|
| `java.version` (`maven.compiler.source/target`) | `1.8` | `25` |
| Runtime JDK | JDK 8 | JDK 25 (LTS-track, released 2025-09) |
| Build tool | Maven + `maven-compiler-plugin 3.14.1`, `maven-shade-plugin 3.6.1`, `maven-javadoc-plugin 3.12.0`, `maven-checkstyle-plugin 3.6.0` | Same tools, JDK 25 compatible versions |
| Bootstrapped packaging | Uber-JAR via shade plugin (main class `the.bytecode.club.bytecodeviewer.BytecodeViewer`) | Same, plus module / multi-release considerations |

**Risk level: HIGH**. The codebase uses several APIs that have been removed or neutered between Java 8 and 25:
- `java.lang.SecurityManager` — deprecated for removal in Java 17, permanently disabled (terminal-deprecated) in Java 24+.
- Reflective `URLClassLoader.addURL` hack — broken since Java 9 due to module encapsulation.
- Reflective `System.getenv().m` field access — fails on Java 9+.
- Nashorn JavaScript engine — removed in Java 15.
- `com.sun.tools.javap.Main` dynamic loading — needs `jdk.jdeps` module on classpath.
- Several dependencies are explicitly annotated in the POM as "Newer versions require Java 11+ / 17+".

Recommend landing on **Java 21 LTS first**, then moving to **Java 25** once the ecosystem stabilizes.

---

## 1. Dependency Compatibility

### 1.1 Dependencies explicitly flagged in `pom.xml` as Java-version-sensitive

| GroupId:Artifact | Current | POM Comment | Required Action |
|---|---|---|---|
| `com.github.weisj:darklaf-core` | `3.0.2` | *"Newer versions require Java 17+"* | Bump to latest 3.x on Java 21; evaluate Darklaf 4.x line if/when available. Java 25 compatible. |
| `com.fifesoft:rsyntaxtextarea` | `3.6.0` | *"Upcoming 4.0 release will require Java 11+"* | Move to 4.x series once target is Java 11+; verify Swing editor behavior. |
| `com.google.googlejavaformat:google-java-format` | `1.7` | *"Newer versions require Java 11+"* | Upgrade to 1.24.x+ (works on Java 21/25). Note: formatter needs `--add-exports` for `jdk.compiler` internals — see §3. |
| `io.github.skylot:jadx-*` | `1.4.7` | *"Newer versions require Java 11+"* | Upgrade to 1.5.x+ (currently requires Java 11, published artifacts verified for Java 17/21). |

### 1.2 Bytecode / ASM / decompiler stack

ASM must understand the class-file versions produced by JDK 25 (classfile major version 69). ASM 9.7+ supports Java 21 (class major 65). For Java 25:

| Artifact | Current | Target |
|---|---|---|
| `org.ow2.asm:asm` (+ `asm-analysis`, `asm-commons`, `asm-tree`, `asm-util`) | `9.9.1` | Keep tracking latest ASM (9.x). Confirm it supports Java 25 class-files at the time of upgrade; otherwise plan to bump concurrently with JDK releases. |
| `org.benf:cfr` | `0.152` | Confirmed to parse Java 21/22 class-files. Monitor upstream for Java 25 support before release cut. |
| `org.bitbucket.mstrobel:procyon-*` | `0.6.0` | Older versions lag on new class-file versions; budget for a maintenance bump. |
| `org.jboss.windup.decompiler:decompiler-fernflower` / `com.github.ThexXTURBOXx:fernflower` | `6.3.9.Final` / `e0d44f4` | Replace with an actively-maintained FernFlower build (e.g. JetBrains upstream snapshots) that supports JDK 21+ class-files. |
| `org.jd:jd-gui` (`1.6.6bcv`) | `1.6.6bcv` | Custom BCV fork; needs validation against JDK 25 class-files. |
| `com.android.tools.smali:smali` / `smali-baksmali` | `3.0.9` | Targets Android DEX, not JDK class-files. Validate on JDK 25 runtime (no class-file-version dependency). |
| `io.github.skylot:jadx-*` | `1.4.7` | See §1.1. |

### 1.3 Runtime / infrastructure dependencies

| Artifact | Current | Notes for Java 25 |
|---|---|---|
| `org.apktool:apktool-*` | `2.12.1` | Current apktool requires Java 11+. Compatible. |
| `de.femtopedia.dex2jar:dex2jar` | `2.4.34` | Verify on JDK 21+. |
| `com.google.guava:guava` | `33.5.0-jre` | JRE flavor supports Java 21. |
| `com.google.code.gson:gson` | `2.13.2` | Compatible. |
| `org.apache.commons:commons-*` (`compress`, `lang3`, `text`) | `1.28.0` / `3.20.0` / `1.15.0` | Compatible. |
| `commons-io:commons-io` | `2.21.0` | Compatible. |
| `commons-cli:commons-cli` | `1.11.0` | Compatible. |
| `commons-codec:commons-codec` | `1.20.0` | Compatible. |
| `org.codehaus.janino:janino` + `commons-compiler` | `3.1.12` | Janino 3.1.x supports Java 17. Re-test compilation of user plugins. |
| `org.slf4j:slf4j-api` | `2.0.17` | Compatible. |
| `org.exbin.bined:bined-*` | `0.2.2` | Active, Java 8+ baseline. Check for updates. |
| `uk.com.robust-it:cloning` | `1.9.12` | Reflective deep-clone. **At risk**: requires `--add-opens` on modules accessed reflectively. Verify and consider replacement. |
| `org.tinyjee.jgraphx:jgraphx` | `3.4.1.3` | Legacy Swing graph lib, unmaintained. Works on modern JDKs but may need `--add-opens java.desktop/...` tweaks. |
| `org.jetbrains:annotations` | `26.0.2-1` | Compatible. |
| `org.objenesis:objenesis` | `3.4` | Compatible with Java 21+. |
| `org.exbin.auxiliary:binary_data*` | `0.2.2` | Compatible. |
| `de.skuzzle:semantic-version` | `2.1.1` | Compatible. |
| `org.abego.treelayout:org.abego.treelayout.core` | `1.0.3` | Compatible. |
| `com.github.javaparser:javaparser-*` | `3.27.1` | Java 21-aware; verify Java 25 grammar handling when available. |
| `com.github.ThexXTURBOXx:webp-imageio` | `901abbd` | JNI binding; ensure native libs exist for target OS/arch. |
| `com.konloch:HTTPRequest`, `safeyaml`, `TaskManager`, `DiskLib` | various | Small utility libs, likely Java 8-baselined and forward compatible. |
| `xpp3:xpp3` | `1.1.4c` | Very old; prefer kxml2 or built-in StAX. |
| `org.graalvm.js:*` (commented out) | `21.2.0` | If re-enabled, GraalVM JS 24.x requires JDK 21+. |

### 1.4 Maven plugins

| Plugin | Current | Action |
|---|---|---|
| `maven-compiler-plugin` | `3.14.1` | Already supports `--release 25`. Keep current; switch from `source`/`target` to `<release>`. |
| `maven-shade-plugin` | `3.6.1` | Latest (as of 2025). Keep. |
| `maven-javadoc-plugin` | `3.12.0` | Confirm compatibility with JDK 25 Javadoc; bump if a newer release lands. |
| `maven-checkstyle-plugin` | `3.6.0` | Checkstyle core must be 10.17+ for Java 21 syntax; verify `checkstyle.xml` rules don't rely on Java 8-only checks. |
| `maven-surefire-plugin` / `maven-failsafe-plugin` | *(not declared)* | Add with explicit `argLine` for required `--add-opens` / `--add-exports`. |

---

## 2. Upgrade Sequencing

A single leap from Java 8 to Java 25 is risky given the number of module-encapsulation and removed-API issues. The recommended sequencing is **phased** and each phase ends with a green build + smoke test of every decompiler/disassembler path.

### Phase 0 — Baseline (no code changes)
1. Freeze `pom.xml` as `v2.13.x-java8-baseline`.
2. Capture existing behaviour by running the full manual smoke suite (see §5) on JDK 8 and saving outputs/screenshots as a regression reference.
3. Ensure CI can run on a JDK 8 agent for baseline comparison.

### Phase 1 — Language-level build upgrade to Java 11
- Switch `java.version` to `11` and change compiler plugin to `<release>11</release>`.
- Resolve all "newer version requires Java 11+" dependency upgrades:
  - `google-java-format` → 1.24.x
  - `jadx-*` → 1.5.x
  - `rsyntaxtextarea` → 4.x (evaluate API drift)
- **First breaking encounters**:
  - `sun.misc.*` imports stop compiling — remap to supported APIs (see §3.2).
  - `URLClassLoader.addURL` reflection (`ClassPathLoader.java`) emits "reflective access" warnings and will require rework.
  - `System.getenv().m` reflection (`MiscUtils.setEnv`) fails at runtime.
  - Deprecation warnings surface for `finalize()`, `Thread.stop`, old `new Integer(int)`, etc.
- Package, run the full smoke suite.

### Phase 2 — Java 17 LTS milestone
- Bump `java.version` to `17`.
- Replace `SecurityManager`-based sandboxing (now deprecated for removal) with an alternative isolation strategy — see §3.1.
- Bump `darklaf-core` to the latest 3.x line that targets Java 17.
- Add runtime `--add-opens` / `--add-exports` flags to the launcher / shade manifest as needed (JavaParser, Cloning, JGraphX, Swing reflection).
- Re-verify all decompilers on Java 17 class-files (class major 61).

### Phase 3 — Java 21 LTS milestone
- Bump `java.version` to `21`.
- Replace Nashorn usage (`JavascriptPluginLaunchStrategy`) entirely — Nashorn was removed in Java 15 (see §3.3).
- Upgrade GraalVM JS dependencies if re-enabling the Graal fallback.
- Audit pattern-matching opportunities (switch-expressions, records) — do not adopt yet; land the compile upgrade first.
- Full build, run shade, verify uber-JAR still starts on JDK 21 with all feature paths.

### Phase 4 — Java 25 upgrade
- Bump `java.version` to `25`; switch to `<release>25</release>`.
- Remove `SecurityManager` code paths entirely — Java 24 made `SecurityManager` disallowed (installation throws). `setSecurityManager` is effectively a no-op/throw; any code still calling it must be gated out.
- Verify `com.sun.tools.javap.Main` loading strategy in `JavapDisassembler` — `javap`'s preferred entry on modern JDKs is `java.util.spi.ToolProvider.findFirst("javap")`.
- Finalize JVM args in the manifest and/or installer scripts (see §4.2).

### Phase 5 — Cleanup / modernization (optional)
- Adopt records for DTOs like `BookResult`, `OfferStatistics`, etc. where identity isn't needed.
- Replace reflective deep-clone (`uk.com.robust-it:cloning`) with explicit copy methods or a maintained alternative (e.g. Kryo). This removes a family of `--add-opens` requirements.
- Consider migrating Swing code to the JavaFX/Compose-Desktop direction **only if** project direction warrants it — this is out of scope for the runtime upgrade.

---

## 3. Breaking Changes (Java 8 → 25)

### 3.1 `SecurityManager` (Critical — affects `SecurityMan.java`, `NullSecurityManagerScanner`, `BytecodeViewer.main`)
- Deprecated for removal in **Java 17** (JEP 411).
- In **Java 18–23**, `System.setSecurityManager(...)` prints a warning and may throw if `-Djava.security.manager=disallow`.
- In **Java 24+** (JEP 486), `System.setSecurityManager(...)` **always throws** `UnsupportedOperationException` when a non-null manager is installed at runtime.
- **Action**: remove the custom `SecurityMan` class entirely. The malware scanner's `NULL_SECURITY_MANAGER` pattern should continue to *detect* the opcode, but BCV must stop *using* a SecurityManager. If sandboxing of loaded plugins is required, adopt:
  - Process isolation (launch plugins in a child `java` process with restricted filesystem/network via OS-level sandboxing), or
  - A `ClassLoader`-based policy that whitelists which classes the plugin may resolve, or
  - External policy tooling outside the JVM.

### 3.2 Internal `sun.*` and JDK-internal access
- `com.sun.tools.javap.Main` is reachable but requires the `jdk.jdeps` module on the module path. Preferred replacement:
  ```java
  ToolProvider.findFirst("javap")
      .orElseThrow()
      .run(System.out, System.err, args);
  ```
  This removes the URLClassLoader-plus-reflection dance in `JavapDisassembler.java` entirely.
- `sun.misc.Unsafe` — not currently used in the searched source tree. If any transitive dependency uses it, expect warnings and deprecation notices; Java 24/25 has been migrating callers to `VarHandle`/`Foreign-Memory API`.

### 3.3 Nashorn JavaScript engine removal
- Affects `JavascriptPluginLaunchStrategy` (`FIRST_PICK_ENGINE = "nashorn"`).
- Removed in Java 15. On Java 17+, `ScriptEngineManager.getEngineByName("nashorn")` returns `null` unless [Nashorn standalone](https://github.com/openjdk/nashorn) is added as a dependency, but the standalone port is officially unmaintained since 2022.
- **Recommended**: switch to GraalVM Polyglot API via `org.graalvm.polyglot:polyglot` + `org.graalvm.js:js` (already wired via `js.version = 21.2.0` but commented out). Keep the `ScriptEngine` facade if possible via `org.graalvm.js:js-scriptengine`.

### 3.4 Reflective module-encapsulation breakage
- `ClassPathLoader.addURL(URL)` uses reflection on `URLClassLoader.addURL`. Since Java 9, the system class loader is **not** a `URLClassLoader`, so the `(URLClassLoader) ClassLoader.getSystemClassLoader()` cast throws `ClassCastException` on any JDK ≥ 9.
  - **Action**: replace with a dedicated `URLClassLoader` created explicitly (as `JavapDisassembler` already does for `java-tools.jar`), or use `Instrumentation.appendToSystemClassLoaderSearch` via a Java Agent.
- `MiscUtils.setEnv` writes to the private `m` field of `System.getenv()`. Fails with `InaccessibleObjectException` on Java 9+ unless `--add-opens java.base/java.util=ALL-UNNAMED` is added.
  - **Action**: remove if possible (process-level env vars are usually immutable), or encapsulate behind a clear "best effort" flag.
- Deep-clone via `uk.com.robust-it:cloning` reflects into arbitrary classes — expect `--add-opens` needs proportional to how many JDK types are cloned.

### 3.5 Deprecated / removed APIs inventory
- `Thread.stop()` / `Thread.suspend()` — removed in Java 21 (degraded earlier). The searched source shows no direct use, but plugins may.
- `Observer`/`Observable` — removed in Java 9. Not used.
- `finalize()` — deprecated for removal. Replace with `Cleaner` / `AutoCloseable` if present (not currently used).
- `java.awt.Toolkit.getDefaultToolkit().getSystemEventQueue()` — requires `AWTPermission("accessEventQueue")`, which fails when SecurityManager is disallowed and a manager is already null. Currently unaffected.
- `new Integer(int)` / `new Double(double)` — deprecated for removal (Java 9). Grep for explicit constructors.
- `Locale(String)` constructors — deprecated in Java 19 in favor of `Locale.of(...)` / `Locale.Builder`.
- `URL` constructors — deprecated in Java 20 for removal; use `URI.create(...).toURL()`.
- `com.sun.image.codec.jpeg` — removed long ago.
- `jdk.internal.ref.Cleaner` — not stable API.
- `javax.annotation.*` (used by the hexviewer) — **not** in JDK 11+; comes from `org.jetbrains:annotations` or `com.google.code.findbugs:jsr305`. Confirm a provider is on the classpath or migrate to `org.jspecify`/`jakarta.annotation`.

### 3.6 Packaging and class-file changes
- Default class-file version at `--release 25` is major 69. Consumers of the shaded JAR must also run on JDK ≥ 25.
- `maven-shade-plugin` already excludes `module-info.class` from merged dependencies — keep. Consider adding a top-level `module-info.java` only if publishing to JPMS-aware consumers.
- `MANIFEST.MF` entries `X-Compile-Source-JDK` / `X-Compile-Target-JDK` will update to `25`; check any downstream tooling that parses these.
- Multi-release JARs: if any dependency ships MR-JARs with Java 17/21 overlays, ensure the shade plugin's filters don't accidentally strip the `META-INF/versions/25/**` tree.

### 3.7 Swing / AWT behavioral changes (UI surface)
- HiDPI / scaling defaults changed in Java 9 and again in 17. Validate that the Darklaf-themed UI renders at the expected DPI on Windows/macOS/Linux.
- `UIManager` default L&F on Linux changed. Validate fallback when Darklaf fails to initialize.
- `Desktop.getDesktop().browse(...)` requires `java.desktop` to be available and, on Wayland, may throw.
- `JFileChooser` behavior when reading network paths changed on Windows 10+.

### 3.8 Removed JDK modules that BCV may pull in
- `java.xml.bind` (JAXB) — removed in Java 11. Not currently a direct dep; verify transitive deps.
- `java.activation` — removed in Java 11.
- `java.corba`, `java.transaction`, `java.xml.ws` — removed in Java 11.

---

## 4. Migration Strategy

### 4.1 Handling deprecated / removed APIs
- **Audit step** (do once per phase): enable `-Xlint:all,-processing,-serial`, `-Xlint:removal`, `--enable-preview` *off*, `-Werror` on CI for clean phases. Capture deprecations to a report file.
- **Removal triage**: for each flagged API, classify as one of:
  - *Replace* — drop-in modern API exists (e.g. `Integer.valueOf`, `Locale.of`, `ToolProvider.findFirst`).
  - *Refactor* — replace with a redesigned component (SecurityMan, URLClassLoader hack).
  - *Isolate* — keep in a dedicated module behind a flag (Nashorn → Graal).
- Ban new uses via a `forbidden-apis` Maven plugin (`de.thetaphi:forbiddenapis-maven-plugin`) tuned for JDK 25.

### 4.2 JVM runtime flags
Plan to ship the uber-JAR with a launcher (shell script / `.bat` / `.exe` wrapper) that sets:
```
--add-opens java.base/java.lang=ALL-UNNAMED
--add-opens java.base/java.util=ALL-UNNAMED
--add-opens java.base/java.lang.reflect=ALL-UNNAMED
--add-opens java.desktop/javax.swing=ALL-UNNAMED
--add-opens java.desktop/java.awt=ALL-UNNAMED
--add-exports jdk.compiler/com.sun.tools.javac.api=ALL-UNNAMED     # google-java-format
--add-exports jdk.compiler/com.sun.tools.javac.file=ALL-UNNAMED
--add-exports jdk.compiler/com.sun.tools.javac.parser=ALL-UNNAMED
--add-exports jdk.compiler/com.sun.tools.javac.tree=ALL-UNNAMED
--add-exports jdk.compiler/com.sun.tools.javac.util=ALL-UNNAMED
--enable-native-access=ALL-UNNAMED                                   # if any FFM used
-Djava.security.manager=disallow                                     # explicit, default on J24+
```
Prune aggressively once each phase stabilizes — avoid shipping opens that are no longer needed.

### 4.3 New language features (opportunistic, Phase 5)
Adoption is *optional* and should not block the upgrade:
| Feature | JEP / Version | Candidate call sites |
|---|---|---|
| `var` local inference | Java 10 | Controllers, loops, try-with-resources |
| Text blocks | Java 15 | Embedded Smali/Java source templates |
| Switch expressions | Java 14 | Decompiler dispatch enums |
| `record` | Java 16 | `BookResult`, `BookStatistics`, `OrderItem` DTOs (if mutability not required by callers) |
| Sealed types | Java 17 | `AbstractCompiler`/`PluginLaunchStrategy` hierarchies |
| Pattern matching for `switch` | Java 21 | Opcode classifiers |
| Virtual threads | Java 21 | Background tasks spawned via `TaskManager` — evaluate carefully, Swing EDT rules still apply |
| Sequenced collections | Java 21 | Tabbed panel ordering |
| String templates | Preview, removed 23 | **Do not adopt** |
| `Unnamed Patterns` | Java 21 preview / 22 | Optional cleanup |

### 4.4 Module system (JPMS) — deferred recommendation
- Do **not** JPMS-modularize BCV during this upgrade. The shaded-JAR distribution and the Swing+plugin architecture are easier to maintain as an unnamed module.
- Do ensure BCV can *run* on a modularized JDK 25 with the flags above.

### 4.5 Dependency modernization discipline
- Pin plugin versions (`<pluginManagement>`), move dependency versions into a parent `<dependencyManagement>` block.
- Add the `versions-maven-plugin` (`org.codehaus.mojo`) to routinely check for updates.
- Add the OWASP dependency-check plugin to continuously scan for vulnerable versions introduced during the upgrade.

---

## 5. Testing Strategy

BCV has no automated test coverage beyond an empty `src/test/java` tree. Any upgrade must be paired with a deliberate, repeatable validation plan; adopt automated tests incrementally.

### 5.1 Build-level checks (every phase)
1. `mvn -U -B clean verify` on the target JDK.
2. `mvn package` followed by `java -jar target/Bytecode-Viewer-2.13.x.jar -help` — uber-JAR must start without reflective-access errors.
3. `java --illegal-access=deny -jar ...` (Java 11–16 phases) and `-Djdk.system.class.loader=...` smoke to surface encapsulation issues.
4. `jdeps --multi-release 25 --ignore-missing-deps target/Bytecode-Viewer-*.jar` to enumerate any lingering JDK-internal or `sun.*` dependencies.
5. `jlink` smoke build of a minimal runtime image (optional) — surfaces module issues.

### 5.2 Feature-level smoke matrix
Run each against the baseline JDK 8 build and the upgraded build; outputs must be byte-identical where feasible (decompiled text) or visually equivalent (GUI).

| Area | Verification |
|---|---|
| Drag-and-drop → decompile JAR | Load a representative JAR, run CFR / FernFlower / Procyon / JADX / JD-GUI / Krakatau panels, diff decompiled text. |
| Java 21/25 class-files as input | Build a tiny sample with records, pattern-matching, sealed types; load and decompile with each engine. |
| APK / DEX load | Open an APK; verify resource tree, Smali disassembly, `dex2jar` conversion, `apktool` decoding. |
| XAPK / APKM | Ensure split-APK loading still works after any Commons-Compress bumps. |
| Built-in Java compiler (`JavaCompiler.java`) | Recompile a decompiled source back to bytecode. |
| Smali / BakSmali assembler | Round-trip a small `.smali` source. |
| Krakatau assembler | Round-trip a Krakatau source. |
| Plugins: Python (Jython), Ruby (JRuby), Groovy, JavaScript | See §5.3 — these are the highest-risk feature area. |
| Malware scanners | Run all modules including `NULL_SECURITY_MANAGER` against a known-positive sample. |
| Search / static analysis | Regex, LDC, method/field references, "Jump to Declaration". |
| Export: Runnable JAR / Zip / APK / Decompile-all-as-Zip | Validate resulting artifact on a fresh JVM. |
| Plugin Writer editor | Syntax highlighting via RSyntaxTextArea, compile, run. |
| UI themes (Darklaf themes, System L&F, HiDPI) | Verify rendering on Windows 11, macOS 14, Ubuntu 22.04/Wayland. |
| I18n (30+ languages, RTL for Arabic) | Sanity check language switch. |
| CLI mode (`-i`, `-o`, `-decompiler`, `-t`, `-english`, `-clean`) | Scripted regression. |

### 5.3 Plugin script engine regression
Highest-risk area due to Nashorn removal and Graal substitution.

| Engine | Current | Plan |
|---|---|---|
| JavaScript | Nashorn (missing on JDK 15+) | Migrate to GraalVM JS; write conformance tests for common plugin patterns (StringDeobfuscator sample). |
| Python | Jython | Jython 2.7.x runs on JDK 21; verify on JDK 25 (historical flakiness with `InetAddress` / `Buffer.flip` covariant returns). |
| Ruby | JRuby | JRuby 9.4.x is JDK 21-capable; JDK 25 support tracked by JRuby team. |
| Groovy | Groovy | Groovy 4.0.x supports JDK 21; watch for Groovy's ongoing metaclass reflection needs — more `--add-opens`. |

Add a minimal plugin per engine that prints "hello from <engine>" and iterates loaded classes via ASM — this becomes a permanent smoke test.

### 5.4 Automated test suite additions (recommended)
- Introduce JUnit 5 + AssertJ under `src/test/java` (scaffolding already present).
- Target first tests at:
  - `MiscUtils.setEnv` (assert graceful failure on modern JDKs rather than crash).
  - `ClassPathLoader.loadClassPath` (behavioral fallback when no URLClassLoader).
  - `JavapDisassembler` — wrap `ToolProvider` path.
  - `SecurityMan` removal — ensure startup doesn't try to install a manager.
  - Class-file round-trip: ASM `ClassReader`/`ClassWriter` on a JDK 25 class, expect no `UnsupportedClassVersionError`.
- Add a small contract test per decompiler: decompile a fixed fixture class, assert that a known method signature appears in the output (tolerates whitespace differences).

### 5.5 Performance & memory checks
- JDK 21+ uses G1 as default; heap ergonomics differ. Re-validate `-Xmx3G` guidance in README for large APKs.
- Capture startup time, decompile-all-classes time on a 1000-class fixture for the baseline and each phase.
- Verify no sudden increase in thread counts (virtual threads side-effects, Graal compilation threads).

### 5.6 Exit criteria per phase
- Zero compile errors, zero `--illegal-access` warnings on startup.
- All smoke matrix items green.
- Uber-JAR size within ±10 % of baseline.
- Startup ≤ 1.3× baseline on identical hardware.
- All four script engines demonstrably load a sample plugin.

---

## 6. Out-of-Scope / Open Questions

These are worth raising with the maintainers before Phase 1 starts:
1. Is future BCV allowed to **drop Java 8 class-file support as runtime**? (Input class-files stay Java 8+; runtime platform is what we're changing.)
2. Will BCV commit to dropping `SecurityManager`-based sandboxing, or is an alternative sandbox a release requirement?
3. Is the JavaScript plugin surface area frozen, or can legacy Nashorn-specific plugins be migrated to Graal JS semantics (ECMAScript 2023, stricter `Object`/`Array` prototypes)?
4. Distribution format — do installers (`install/` directory) ship a bundled JRE via `jlink`, or do users bring their own JDK? That choice drives where the `--add-opens` flags live.
5. Retention of `uk.com.robust-it:cloning` — an unmaintained, reflection-heavy dependency that will compound `--add-opens` pressure; replacing it is recommended.

---

## 7. Phase Checklist (condensed)

- [ ] Phase 0 — Baseline JDK 8 build & smoke captured
- [ ] Phase 1 — JDK 11 baseline green (compiler plugin `<release>11</release>`, Java-11-requiring deps bumped)
- [ ] Phase 2 — JDK 17 LTS green (SecurityManager removed, Darklaf on 3.x-Java-17, JVM flags first pass)
- [ ] Phase 3 — JDK 21 LTS green (Nashorn replaced by Graal JS, JavaParser / ASM validated on class-major 65)
- [ ] Phase 4 — JDK 25 green (all reflective hacks replaced or flagged, `jdeps` clean, uber-JAR starts without warnings)
- [ ] Phase 5 — Optional modernization (records, sealed types, virtual threads, deep-clone replacement)

End of plan.
