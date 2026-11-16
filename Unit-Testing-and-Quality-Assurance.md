## Unit Testing & Quality Assurance

**Contributor:** Aidan Ramnarine - Unit Testing & Quality Assurance

**Student ID:** 816039422

**Package:** `src/test/java/com/spyj/`

**Demo video:** [YouTube link - add after upload]

To ensure the reliability and correctness of the telemetry data collection, SpyJ includes a comprehensive suite of automated tests. The testing infrastructure is built using **JUnit 5** for test execution and assertions, **Mockito** for mocking complex BlueJ API events, and **JaCoCo** for generating code coverage reports. 

The test suites validate internal components independently of the BlueJ GUI interface, achieving the required code coverage target of at least 75%.

---

### Testing Architecture

All tests are located in `src/test/java/com/spyj/` and mirror the package structure of the main source code. The Maven `pom.xml` is configured with the `maven-surefire-plugin` to automatically execute tests during the `mvn test` lifecycle phase.

**Key Dependencies:**
- `junit-jupiter` (v5.10.2)
- `mockito-core` (v5.11.0)
- `jacoco-maven-plugin` (v0.8.11)

---
---

### Test Suites

The testing strategy is divided into two main categories: testing the core Observer/Data Aggregation logic (Logger Package) and testing the translation of BlueJ events into telemetry data (Listener Package).

| Test Class | Component Tested | Key Validations |
|------------|------------------|-----------------|
| `SpyJLoggerTest` | `SpyJLogger` | Verifies the Observer pattern (subscribers are notified). Ensures that a `RuntimeException` thrown by one subscriber does not break the logging loop for others. |
| `EventStoreTest` | `EventStore` | Verifies event appending, retrieval and filtering by `EventType`, and clearing the store. |
| `StatsTrackerTest` | `StatsTracker` | Validates the mathematical aggregations. Tests compilation success rate percentages, total/longest/average idle time calculations, and error frequency tracking. Also covers active typing time vs idle share, burst cadence, time-to-fix after a failed compile, error grouping (top 3), class/project lifecycle counts, execution statistics, `reset()`, and null/empty input handling. |
| `ClassListenerTest` | `ClassListener` | Mocks `ClassEvent` and `BClass` to verify that class creation, modification, and deletion events are correctly recorded with the proper `EventType`. |
| `CompilationListenerTest` | `CompilationListener` | Mocks `CompileEvent` to verify that successful, failed, and error compilation events are logged with the correct `EventType` (`COMPILE_SUCCEEDED`, `COMPILE_FAILED`, `COMPILE_ERROR`). |
| `ExecutionListenerTest` | `ExecutionListener` | Mocks `InvocationFinishedEvent` to verify that normal exits are logged as `EXECUTION_SUCCEEDED` and abnormal exits as `EXECUTION_EXCEPTION`. |
| `EditorListenerTest` | `EditorListener` | Mocks JavaFX `Stage`, `Scene` and key events to verify typing bursts and idle periods are recorded. Checks that single keystrokes, non-typing keys (Shift, arrows, F5, Esc, Caps Lock) and copy shortcuts are ignored, that editing keys and paste are counted, that BlueJ's main window and non-editor windows are ignored, and that each stage is hooked only once. |
| `ProjectListenerTest` | `ProjectListener` | Mocks `PackageEvent`, `BProject` and `BlueJ` to verify a project is recorded as opened once and as closed only when no projects remain, that re-opening works, and that BlueJ API failures are handled without throwing. |

In total the suite contains **54 tests** across **8 test classes**.

#### Logger Tests
Because the `Logger` package handles pure data logic, these tests do not require complex mocking. They focus on state verification. For example, `StatsTrackerTest` feeds a sequence of `TelemetryEvent` objects into the tracker and asserts that the output of `getStats()` contains the exact expected calculations (e.g., feeding 2 successful and 1 failed compile must return a `Success Rate (%)` of `66.67`).

#### Listener Tests
Testing the listener classes is complex because they rely heavily on the BlueJ API (`bluej.extensions2`), which cannot be instantiated outside of a running BlueJ environment. To solve this, Mockito is used to create fake BlueJ events. 
For example, in `ClassListenerTest`, a fake `ClassEvent` is created, and Mockito is used to define what `event.getBClass().getJavaFile()` returns. The test then triggers `listener.classStateChanged(fakeEvent)` and verifies (using `Mockito.verify`) that the `SpyJLogger` received the event with the correct `EventType.CLASS_CREATED` or `CLASS_MODIFIED`.

`EditorListenerTest` goes one step further because the editor listener hooks into JavaFX windows. Mockito's static mocking replaces `Platform`, `Window` and `PauseTransition`, so typing bursts and idle timeouts can be simulated instantly without opening a real window. `ProjectListenerTest` mocks the BlueJ `BlueJ`, `BProject` and `BPackage` objects, and replaces `Platform.runLater` so the close handling runs immediately.

---

### Code Coverage (JaCoCo)

To ensure the test suite is actually exercising the codebase rather than just passing trivially, SpyJ uses **JaCoCo** to generate coverage reports. 

To run the full test suite and generate the coverage report, execute:
```bash
mvn clean test
```

The HTML report is generated at `target/site/jacoco/index.html`. To run a single test class, use `mvn -Dtest=StatsTrackerTest test`.

#### Results

**Tests run:** 54, **Failures:** 0, **Errors:** 0

| Package | Instruction coverage | Branch coverage |
|---------|----------------------|-----------------|
| `com.spyj.logger` | 99% | 97% |
| `com.spyj.listener` | 85% | 79% |
| `com.spyj` (`SpyJ.java`) | 0% | 0% |
| **Total** | **93%** (2,525 of 2,706 instructions) | **86%** (165 of 190 branches) |

Overall, 531 of 576 lines (92%) and 74 of 85 methods (87%) are covered, which exceeds the 75% target.

#### Limitations
- `SpyJ.java` is the plugin entry point and is created by BlueJ itself, so it is not unit tested. The components it wires together are tested individually.
- Some `EditorListenerTest` tests wait 20 ms so a typing burst has a measurable duration, so they depend on real elapsed time.
- Mockito's Byte Buddy library officially supports Java up to 22, so the `pom.xml` sets `-Dnet.bytebuddy.experimental=true` in the surefire `argLine` for newer JDKs (the tests were run on Java 27).
- Coverage figures were generated from the current source code. Re-run `mvn clean test` after new classes are added.