## Introduction

SpyJ is a BlueJ extension for collecting, formatting, and analysing
telemetry data from coding sessions.

---

### Project Purpose

SpyJ is a BlueJ IDE extension built to passively collect and report on student coding behaviour. Without interrupting the student's workflow, SpyJ silently observes each session — capturing project and class lifecycle events, editor typing patterns, compilation attempts, and program executions — then produces a structured JSON export and a human-readable PDF report the moment BlueJ closes. The goal is to give insight into *how* students write code, not just *what* they produce: how often they compile, how they recover from errors, how long they spend typing versus idling.

---

### Project Scope

SpyJ captures four categories of BlueJ events: **project/class lifecycle** actions (create, open, modify, delete, close), **editor interactions** (typing bursts, idle time, keystroke cadence), **compilation events** (success/failure, error codes and line numbers, inter-compile intervals), and **program executions** (normal exits and runtime exceptions). Student privacy is protected by deliberately excluding source code content, raw keystrokes, and any activity outside BlueJ.

At session end, SpyJ exports a **timestamped JSON file** (with full event details and session-level aggregates) and a **two-page PDF report** (session summary stats, compilation success rate, activity charts, class/method timeline, and error frequency table). All event data is held in-memory during the session; nothing is written to disk until BlueJ shuts down.

---

### Team

| Name | Student ID | Role |
|------|------------|------|
| Mykel Dedier | 816042057 | Extension Entry Point, Event Capture & Data Logging |
| Caitlyn Maharaj | 816039787 | Data Formatting & Export |
| Aidan Ramnarine | 816039422 | Unit Testing & Quality Assurance |

---

### Roles & Contributions

#### Mykel Dedier — Event Capture & Data Logging

Designed and implemented the core telemetry data capture system. This includes the **Logger** and **Listener** packages using the Observer pattern. Also implemented the main `SpyJ` extension entry point and plugin lifecycle management.

#### Caitlyn Maharaj — Data Formatting & Export

Implemented the **Format** package. This covers the `LogFormatter` strategy interface, `JSONFormatter` (Gson-based event serialisation), `PDFFormatter` (Apache PDFBox two-page report with charts and tables), `SessionSummaryBuilder` (stats-to-report-fields mapping), and the Command-pattern export structure (`Command`, `ExportCommand`, `CommandInvoker`, `ReportExporter`).

#### Aidan Ramnarine — Unit Testing & Quality Assurance

Designed and implemented the automated **test suite** using JUnit 5 and Mockito. Configured JaCoCo for code coverage reporting and established the project's quality assurance target of ≥ 75% coverage. Test classes include `SpyJLoggerTest`, `EventStoreTest`, `StatsTrackerTest`, `ClassListenerTest`, `CompilationListenerTest`, and `ExecutionListenerTest`.

---

## How to Run

### Prerequisites

| Requirement | Version |
|-------------|---------|
| [Java JDK](https://adoptium.net/) | 21 or later |
| [Apache Maven](https://maven.apache.org/) | 3.8 or later |
| [BlueJ](https://www.bluej.org/) | 5.x or later (Extensions API v2) |

Verify your environment before building:
```bash
java -version
mvn -version
```

---

### Build the Extension JAR

From the project root (the directory containing `pom.xml`), run:

```bash
mvn clean package
```

This compiles all sources, runs the test suite, and produces the shaded JAR at:

```
target/spyj-1.0-SNAPSHOT.jar
```

> **Note:** The shade plugin bundles all runtime dependencies (Gson, PDFBox) into this single JAR. The BlueJ API and JavaFX dependencies are marked `provided` and are supplied by BlueJ at runtime.

---

### Install in BlueJ

1. Locate your BlueJ extensions directory. The default paths are:
   - **Windows:** `%APPDATA%\BlueJ\extensions2\`
   - **macOS:** `~/Library/Application Support/BlueJ/extensions2/`
   - **Linux:** `~/.bluej/extensions2/`
2. Copy the built JAR into that directory:
   ```bash
   cp target/spyj-1.0-SNAPSHOT.jar ~/.bluej/extensions2/spyj.jar
   ```
3. Start (or restart) BlueJ. SpyJ will load automatically — no further configuration is needed.
4. Work normally in BlueJ. When BlueJ closes, the JSON and PDF reports are written to:
   ```
   target/reports/<session-id>.json
   target/reports/<session-id>.pdf
   ```
   The exact paths are also printed to BlueJ's log output on shutdown. The location of the target folder differs per system

---

### Generate Javadocs

To generate the API documentation for all packages:

```bash
mvn javadoc:javadoc
```

The docs are generated at:
```
target/reports/apidocs/index.html
```
> **Note:** The JavaDocs for this project is also hosted on the following github page: https://xerzx.github.io/SpyJ/

To open them directly from the terminal:

```bash
# Linux
xdg-open target/reports/apidocs/index.html

# macOS
open target/reports/apidocs/index.html

# Windows (Git Bash / PowerShell)
start target/reports/apidocs/index.html
```

---

## Code Documentation

- [Event Capture and Data Logging](Event-Capture-and-Data-Logging)
- [Data Formatting and Export](Data-Formatting-and-Export)
- [Project README (Combined Doc)](https://github.com/XerzX/SpyJ/blob/main/README.md)

## Contributions

- Mykel Dedier — Extension Entry Point, Event Capture & Data Logging
- Caitlyn Maharaj — Data Formatting and Export
- Aidan Ramnarine — Unit Testing & Quality Assurance