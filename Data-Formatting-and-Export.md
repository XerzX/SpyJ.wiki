# Data Formatting and Export

**Contributor:** Caitlyn Maharaj  
**Package:** `com.spyj.format`

## Purpose and Scope

The formatting and export package converts collected telemetry and session statistics into JSON and PDF reports.

Its responsibilities include:

- Preparing session metadata and statistics for reporting.
- Serialising all supplied telemetry events into JSON.
- Producing a two-page PDF containing summaries, charts and event information.
- Saving reports to files.
- Supporting export commands through a background executor.
- Demonstrating report generation using controlled sample data.

Telemetry collection is handled by the logger and listener packages. This package consumes the events and statistics they provide.

## Contents

- [Package Overview](#package-overview)
- [Class Documentation](#class-documentation)
- [Strategy Pattern](#strategy-pattern)
- [Command Pattern](#command-pattern)
- [SOLID Principles](#solid-principles)
- [Setup and Running](#setup-and-running)
- [Testing and Evaluation](#testing-and-evaluation)
- [Limitations](#limitations)
- [Dependencies](#dependencies)

## Package Overview

| Class or interface | Responsibility |
|---|---|
| `LogFormatter` | Defines the common report-formatting operation |
| `JSONFormatter` | Converts session data and events into JSON |
| `PDFFormatter` | Generates the PDF report |
| `SessionSummaryBuilder` | Converts tracked statistics into report fields |
| `Command` | Defines an executable operation |
| `ExportCommand` | Formats and saves one report |
| `CommandInvoker` | Executes submitted commands using a single worker |
| `ReportExporter` | Coordinates synchronous JSON and PDF session export |
| `FormattingDemo` | Demonstrates report generation using sample data |

### Package Class Diagram

The diagram shows the main relationships within the formatting package. External logger classes and library dependencies are omitted for readability.

```mermaid
classDiagram
    direction TB

    class LogFormatter {
        <<interface>>
        +format(events, sessionSummary) byte[]
    }

    class JSONFormatter {
        +format(events, sessionSummary) byte[]
    }

    class PDFFormatter {
        +format(events, sessionSummary) byte[]
    }

    class Command {
        <<interface>>
        +execute() void
    }

    class ExportCommand {
        -LogFormatter formatter
        -List events
        -Map summary
        -Path output
        +execute() void
    }

    class CommandInvoker {
        -ExecutorService worker
        +submit(command) Future
        +close() void
    }

    class SessionSummaryBuilder {
        +build(tracker, sessionId, studentId, start, end) Map
    }

    class ReportExporter {
        +export(store, tracker, sessionId, studentId, start, end) void
    }

    class FormattingDemo {
        +main(args)$ void
    }

    LogFormatter <|.. JSONFormatter
    LogFormatter <|.. PDFFormatter
    Command <|.. ExportCommand

    ExportCommand --> LogFormatter : stores selected formatter
    CommandInvoker ..> Command : executes

    ReportExporter ..> SessionSummaryBuilder : builds summary
    ReportExporter ..> JSONFormatter : creates JSON
    ReportExporter ..> PDFFormatter : creates PDF

    FormattingDemo ..> SessionSummaryBuilder : builds sample summary
    FormattingDemo ..> ExportCommand : creates
    FormattingDemo ..> CommandInvoker : submits commands
```

Generic type arguments and parameter types are shortened in diagrams. The source files contain the complete Java declarations.

## Class Documentation

### LogFormatter

**Author:** Caitlyn Maharaj  
**Source:** [LogFormatter.java](https://github.com/XerzX/SpyJ/blob/main/src/main/java/com/spyj/format/LogFormatter.java)

Defines the shared interface implemented by report formatters.

```java
byte[] format(
    List<TelemetryEvent> events,
    Map<String, Object> sessionSummary
) throws IOException;
```

| Parameter | Description |
|---|---|
| `events` | Telemetry events to include in the report |
| `sessionSummary` | Session metadata and calculated statistics |

**Returns:** Report content as a byte array.

**Exception:** `IOException` if an implementation encounters an input/output problem while generating the report.

The interface handles content generation. File saving is handled by export classes.

### JSONFormatter

**Author:** Caitlyn Maharaj  
**Source:** [JSONFormatter.java](https://github.com/XerzX/SpyJ/blob/main/src/main/java/com/spyj/format/JSONFormatter.java)

Implements `LogFormatter` using Gson.

#### Field

| Field | Purpose |
|---|---|
| `gson` | Serialises data with pretty printing and inclusion of null values |

#### Formatting Process

1. Copies the supplied session summary into a report map.
2. Converts each event into a map containing its timestamp, type and details.
3. Stores the complete event list under the `events` field.
4. Serialises the report to JSON.
5. Returns the JSON as UTF-8 bytes.

Each event has this structure:

```json
{
  "timestamp": "2026-11-09T10:00:01Z",
  "type": "CLASS_CREATED",
  "details": {
    "Class": "HelloWorld"
  }
}
```

Timestamps use `Instant.toString()`. Event types use their enum names.

Null values remain visible in the JSON so unavailable measurements are not silently omitted.

The formatter includes all supplied events and does not write files directly.

### PDFFormatter

**Author:** Caitlyn Maharaj  
**Source:** [PDFFormatter.java](https://github.com/XerzX/SpyJ/blob/main/src/main/java/com/spyj/format/PDFFormatter.java)

Implements `LogFormatter` using Apache PDFBox to generate a two-page A4 report.

#### Main Methods

| Method | Responsibility |
|---|---|
| `format()` | Creates the document and returns its PDF bytes |
| `addSummaryPage()` | Adds session information and summary charts |
| `addEventsPage()` | Adds progression events, error frequencies and compilation intervals |
| `getNumber()` | Retrieves a numeric summary value when available |
| `drawCompilationChart()` | Draws successful and failed compilation counts |
| `drawActivityChart()` | Draws available activity measurements |
| `drawCompilationIntervals()` | Displays gaps between compilation completions |
| `writeLine()` | Writes text while keeping it within the page width |

#### Page One: Session Summary

The first page displays:

- Session and student identifiers.
- Start and end times.
- Session duration.
- Active typing time.
- Recorded editor idle time.
- Total, successful and failed compilations.
- Total runs.
- Compilation success rate.
- Compilation results chart.
- Activity chart.

The compilation success rate is:

```text
Successful compilations / Total compilations × 100
```

For example, one successful compilation out of three attempts produces a success rate of approximately `33.3%`.

If the required values are unavailable or there are no compilation attempts, the report displays “Not available”.

The compilation chart uses the same scale for successful and failed compilation counts.

The activity chart uses full-session active and idle measurements when available. Otherwise, it uses active typing time and recorded editor idle time, with a label explaining that full-session measurements are unavailable.

#### Page Two: Progression and Errors

The progression section selects `CLASS_CREATED` and `METHOD_DEFINED` events, sorts them by timestamp and displays up to nine entries.

Class and method details are included when supplied in the event data.

The error frequency table counts `COMPILE_ERROR` events by their exact error message. Missing messages appear as “Unknown error”.

Up to eight distinct error messages are displayed in their order of first occurrence. The table is not ranked by frequency.

#### Compilation Intervals

Compilation completion events are selected from `COMPILE_SUCCEEDED` and `COMPILE_FAILED`, then sorted by timestamp.

Intervals are calculated between consecutive completion events.

The report displays up to three intervals and calculates the average across all available intervals.

These measurements represent time between compilation completions. They do not measure how long each compilation took.

#### Text Handling

Long text is shortened to fit the available width.

Characters outside the supported printable ASCII range are replaced with `?`.

The JSON report retains the full event details when the PDF shortens or limits displayed information.

### SessionSummaryBuilder

**Author:** Caitlyn Maharaj  
**Source:** [SessionSummaryBuilder.java](https://github.com/XerzX/SpyJ/blob/main/src/main/java/com/spyj/format/SessionSummaryBuilder.java)

Converts `StatsTracker` statistics into the field names expected by the formatters.

#### Main Operation

```java
build(tracker, sessionId, studentId, start, end)
```

| Parameter | Purpose |
|---|---|
| `tracker` | Supplies recorded statistics |
| `sessionId` | Identifies the session |
| `studentId` | Identifies the student or supplies a placeholder |
| `start` | Session start time |
| `end` | Session end time |

The method returns a summary map.

It reads the tracker sections named `Compilation`, `Execution` and `Editor Interactions`.

#### Summary Fields

| Field | Meaning |
|---|---|
| `session_id` | Session identifier |
| `student_id` | Student identifier or placeholder |
| `start_time` | Session start time as text |
| `end_time` | Session end time as text |
| `session_duration` | Elapsed session time in milliseconds |
| `active_time` | Full-session active time; currently unavailable |
| `idle_time` | Full-session idle time; currently unavailable |
| `active_typing_time` | Recorded active typing time in milliseconds |
| `recorded_editor_idle_time` | Recorded editor idle time in milliseconds |
| `total_compilations` | Total compilation count |
| `successful_compilations` | Successful compilation count |
| `failed_compilations` | Failed compilation count |
| `total_runs` | Recorded execution count |

Session duration is calculated using the difference between the start and end times.

Full-session `active_time` and `idle_time` are set to `null`. Editor measurements are reported separately because they do not necessarily account for the complete session.

#### Validation

The builder rejects an end time earlier than the start time.

Its `getSection()` helper checks that each required statistics section exists and contains a map. Invalid sections cause an `IllegalArgumentException`.

### Command

**Author:** Caitlyn Maharaj  
**Source:** [Command.java](https://github.com/XerzX/SpyJ/blob/main/src/main/java/com/spyj/format/Command.java)

Defines the operation implemented by executable commands.

```java
void execute() throws IOException;
```

The method performs the command’s work.

An `IOException` can be passed to the caller if report generation or file writing fails.

### ExportCommand

**Author:** Caitlyn Maharaj  
**Source:** [ExportCommand.java](https://github.com/XerzX/SpyJ/blob/main/src/main/java/com/spyj/format/ExportCommand.java)

Represents the instruction to format and save one report.

#### Fields

| Field | Purpose |
|---|---|
| `formatter` | Selected report-formatting strategy |
| `events` | Event list used for the export |
| `summary` | Session summary used for the export |
| `output` | Destination file path |

The constructor receives these four values.

The event list and summary map are copied when the command is created. These are shallow copies: nested objects and the event objects themselves are not duplicated.

#### Execution Process

1. Calls `formatter.format(events, summary)`.
2. Creates the destination directory if necessary.
3. Writes the returned bytes to the output file.

An existing file at the destination is replaced.

The command supports either JSON or PDF without containing separate formatting logic for each.

### CommandInvoker

**Author:** Caitlyn Maharaj  
**Source:** [CommandInvoker.java](https://github.com/XerzX/SpyJ/blob/main/src/main/java/com/spyj/format/CommandInvoker.java)

Executes submitted commands using a single-thread executor.

#### Field

| Field | Purpose |
|---|---|
| `worker` | Executor responsible for running submitted commands |

#### Methods

| Method | Behaviour |
|---|---|
| `submit(Command command)` | Submits a command and returns a `Future<Void>` |
| `close()` | Shuts down the executor and waits for submitted work to finish |

The invoker rejects a null command.

The returned future allows the caller to wait for completion and detect execution failures. A failure during command execution is reported through `Future.get()` as an `ExecutionException`.

Commands run one at a time on the worker.

Although submission uses a background worker, calling `Future.get()` blocks the calling thread until the command completes.

The class implements `AutoCloseable` so it can be used in a try-with-resources statement.

### ReportExporter

**Author:** Caitlyn Maharaj  
**Source:** [ReportExporter.java](https://github.com/XerzX/SpyJ/blob/main/src/main/java/com/spyj/format/ReportExporter.java)

Coordinates the synchronous generation and saving of both session reports.

Its `export()` method receives the event store, statistics tracker, session identifier, student identifier and session start and end times.

#### Export Process

1. Retrieves events from `EventStore`.
2. Creates the summary using `SessionSummaryBuilder`.
3. Generates JSON and PDF bytes.
4. Creates the report directory if necessary.
5. Writes both report files.
6. Prints the saved-file locations.

The files are written to:

```text
target/reports/<session-id>.json
target/reports/<session-id>.pdf
```

These locations are relative to the application's working directory.

The extension invokes this exporter during shutdown to save the collected session data.

`ReportExporter` does not use `CommandInvoker`. Its export operation runs synchronously.

### FormattingDemo

**Author:** Caitlyn Maharaj  
**Source:** [FormattingDemo.java](https://github.com/XerzX/SpyJ/blob/main/src/main/java/com/spyj/format/FormattingDemo.java)

Demonstrates the package using controlled sample data.

The demonstration uses a fixed 60-second session with events representing:

- Class creation.
- Method definition.
- An editor typing burst.
- An editor idle period.
- Repeated and different compilation errors.
- Two failed compilations.
- One successful compilation.

Events are passed directly to `EventStore` and `StatsTracker`.

The summary is prepared by `SessionSummaryBuilder`.

JSON and PDF export commands are submitted through `CommandInvoker`. The demonstration waits for completion before printing the saved-file messages.

#### Output Files

```text
target/sample-report.json
target/sample-report.pdf
```

The demonstration is a manual report-generation example. It is not a JUnit test or proof that all extension features work inside BlueJ.

## Strategy Pattern

**Contributor:** Caitlyn Maharaj

The Strategy pattern allows report-formatting behaviour to be selected through a shared interface.

### Pattern Roles

| Role | Implementation |
|---|---|
| Strategy interface | `LogFormatter` |
| Concrete strategies | `JSONFormatter`, `PDFFormatter` |
| Context | `ExportCommand` |

`ExportCommand` holds a `LogFormatter` reference and delegates report generation to it.

### Class Diagram

```mermaid
classDiagram
    direction TB

    class LogFormatter {
        <<interface>>
        +format(events, sessionSummary) byte[]
    }

    class JSONFormatter {
        +format(events, sessionSummary) byte[]
    }

    class PDFFormatter {
        +format(events, sessionSummary) byte[]
    }

    class ExportCommand {
        -LogFormatter formatter
        +execute() void
    }

    LogFormatter <|.. JSONFormatter
    LogFormatter <|.. PDFFormatter
    ExportCommand --> LogFormatter : delegates formatting
```

### Annotated Example

```java
// Select the JSON strategy when constructing the command.
Command jsonCommand = new ExportCommand(
    new JSONFormatter(), events, summary, jsonOutput
);

// Execute formatting and file saving.
jsonCommand.execute();
```

Inside `ExportCommand.execute()`, the selected strategy is called through the interface:

```java
// The command does not need to know how the format is produced.
byte[] content = formatter.format(events, summary);
```

Passing a `PDFFormatter` instead selects PDF output without changing `ExportCommand`.

### Benefits

- Separates JSON and PDF formatting logic.
- Allows export code to depend on a shared interface.
- Supports additional formatter implementations without changing `ExportCommand`.
- Makes each formatter easier to test independently.

### Code References

- [LogFormatter interface](https://github.com/XerzX/SpyJ/blob/main/src/main/java/com/spyj/format/LogFormatter.java)
- [JSONFormatter implementation](https://github.com/XerzX/SpyJ/blob/main/src/main/java/com/spyj/format/JSONFormatter.java)
- [PDFFormatter implementation](https://github.com/XerzX/SpyJ/blob/main/src/main/java/com/spyj/format/PDFFormatter.java)
- [ExportCommand formatter field and execute method](https://github.com/XerzX/SpyJ/blob/main/src/main/java/com/spyj/format/ExportCommand.java)

## Command Pattern

**Contributor:** Caitlyn Maharaj

The Command pattern represents an export request as an object containing the information needed to perform it.

### Pattern Roles

| Role | Implementation |
|---|---|
| Command interface | `Command` |
| Concrete command | `ExportCommand` |
| Invoker | `CommandInvoker` |
| Client in the demonstration | `FormattingDemo` |
| Work performed | Formatting through `LogFormatter` and saving through `Files` |

There is no separate application-specific receiver class. `ExportCommand` coordinates formatting and file writing directly.

### Class Diagram

```mermaid
classDiagram
    direction TB

    class Command {
        <<interface>>
        +execute() void
    }

    class ExportCommand {
        -LogFormatter formatter
        -List events
        -Map summary
        -Path output
        +execute() void
    }

    class CommandInvoker {
        -ExecutorService worker
        +submit(command) Future
        +close() void
    }

    class FormattingDemo {
        +main(args)$ void
    }

    Command <|.. ExportCommand
    CommandInvoker ..> Command : calls execute
    FormattingDemo ..> ExportCommand : creates
    FormattingDemo ..> CommandInvoker : submits to
```

### Annotated Example

The following example shows the submission process used by the demonstration:

```java
// Package the report data, formatter and destination into a command.
Command jsonCommand = new ExportCommand(
    new JSONFormatter(), events, summary, jsonOutput
);

try (CommandInvoker invoker = new CommandInvoker()) {
    // Submit the command to the worker.
    Future<Void> result = invoker.submit(jsonCommand);

    // Wait for completion and surface any execution failure.
    result.get();
}
```

The invoker works with the `Command` interface. It does not need to understand JSON, PDF or the report fields.

### Benefits

- Separates the request to export from the mechanism that executes it.
- Keeps the information needed for one export together.
- Allows commands to be submitted to a worker.
- Provides a future for completion and error handling.
- Allows other command implementations to use the same invoker.

Undo and redo are not implemented.

### Code References

- [Command interface](https://github.com/XerzX/SpyJ/blob/main/src/main/java/com/spyj/format/Command.java)
- [ExportCommand implementation](https://github.com/XerzX/SpyJ/blob/main/src/main/java/com/spyj/format/ExportCommand.java)
- [CommandInvoker submit and close methods](https://github.com/XerzX/SpyJ/blob/main/src/main/java/com/spyj/format/CommandInvoker.java)
- [FormattingDemo client](https://github.com/XerzX/SpyJ/blob/main/src/main/java/com/spyj/format/FormattingDemo.java)

## SOLID Principles

The package supports SOLID through the following design choices.

### Single Responsibility Principle

Responsibilities are separated across classes:

- `JSONFormatter` handles JSON representation.
- `PDFFormatter` handles PDF representation.
- `SessionSummaryBuilder` prepares report fields.
- `ExportCommand` handles one formatting-and-saving request.
- `CommandInvoker` manages command execution.
- `ReportExporter` coordinates the export of both session reports.

For example, changing the JSON representation does not require changing the executor.

`PDFFormatter` still contains several layout and calculation responsibilities. Extracting calculations into dedicated components would make them easier to test and reduce the class's responsibilities further.

### Open/Closed Principle

A new format can implement `LogFormatter` and be supplied to `ExportCommand` without modifying the command's implementation.

Similarly, a new operation can implement `Command` and be submitted to `CommandInvoker`.

This extensibility applies to those interface-based components. `ReportExporter` explicitly creates JSON and PDF formatters, so changing its fixed set of output formats would require modifying that coordinator.

### Liskov Substitution Principle

`JSONFormatter` and `PDFFormatter` can both be used where a `LogFormatter` is expected.

For valid report input, each returns bytes representing its selected format.

`ExportCommand` relies on that shared contract rather than implementation-specific operations.

The returned bytes have different formats, so the caller must select an appropriate destination filename and extension.

### Interface Segregation Principle

The interfaces are small and focused:

- `LogFormatter` declares only `format()`.
- `Command` declares only `execute()`.

A formatter is not required to implement file saving or command scheduling.

### Dependency Inversion Principle

`ExportCommand` depends on `LogFormatter`, and `CommandInvoker` depends on `Command`.

The formatter is supplied to `ExportCommand` through its constructor. This allows a different implementation to be provided without changing the command.

`ReportExporter` currently constructs concrete formatters itself. Constructor injection could further reduce its dependence on those implementations.

## Setup and Running

### Prerequisites

- JDK 21.
- Apache Maven.
- A copy of the SpyJ repository with its `pom.xml` and required local dependencies.
- A Java-capable IDE such as Visual Studio Code.

BlueJ is required for testing the installed extension. The standalone formatting demonstration can be run from the Java project.

### Build the Project

Open a terminal in the project root, where `pom.xml` is located.

Run:

```powershell
mvn compile
```

Check that Maven reports `BUILD SUCCESS`.

Compilation confirms that the source builds. It does not confirm that automated tests ran.

### Run the Formatting Demonstration

1. Open the SpyJ project folder in Visual Studio Code.
2. Allow the Java project and Maven dependencies to load.
3. Open `src/main/java/com/spyj/format/FormattingDemo.java`.
4. Select **Run** above its `main()` method.
5. Wait for the JSON and PDF saved-file messages.
6. Open the generated files in the `target` folder.

From PowerShell at the project root, the files can be opened with:

```powershell
Invoke-Item .\target\sample-report.json
Invoke-Item .\target\sample-report.pdf
```

### Expected Demonstration Results

| Item | Expected result |
|---|---|
| Session duration | 60,000 ms |
| Active typing time | 30,000 ms |
| Recorded editor idle time | 10,000 ms |
| Total compilations | 3 |
| Successful compilations | 1 |
| Failed compilations | 2 |
| Compilation success rate | 33.3% |
| “Cannot find symbols” error count | 2 |
| “';' expected” error count | 1 |
| Full-session active and idle time | Unavailable |
| Output files | JSON and two-page PDF |

The typing and editor idle measurements do not cover the entire 60-second session. The remaining time should not automatically be classified as active or idle.

### Session Export

The extension's shutdown path calls `ReportExporter` to export recorded session data.

Session reports are saved under:

```text
target/reports/
```

The actual location depends on the working directory of the process running the extension.

The standalone demonstration does not install the extension into BlueJ. BlueJ installation and complete extension operation should be documented in the shared project setup instructions.

## Testing and Evaluation

### Manual Demonstration

`FormattingDemo` provides controlled data for checking:

- Whether both report files are generated.
- Whether JSON contains the supplied events and summary.
- Whether compilation totals and success rate agree.
- Whether repeated error messages are counted together.
- Whether class and method events appear in the progression section.
- Whether activity measurements are clearly labelled.
- Whether the PDF is readable and remains within its two-page layout.

The demonstration uses sample events. It does not establish that BlueJ listeners capture every event correctly.

### Automated Tests

Run the project's automated tests from the project root:

```powershell
mvn test
```

Read the test summary and confirm that tests actually ran. `BUILD SUCCESS` together with “No tests to run” is not evidence of passing tests.

The team's testing documentation should record the actual test count, failures, errors, skipped tests and coverage for the tested revision.

### Recommended Formatting Test Cases

The following cases identify useful checks. They are not a claim that every test has already been implemented.

| Component | Check | Expected behaviour |
|---|---|---|
| `JSONFormatter` | Parse generated JSON | Valid JSON with session fields and events |
| `JSONFormatter` | Empty event list | An empty `events` array |
| `JSONFormatter` | Null summary values | Null values remain present |
| `JSONFormatter` | Quotes and special characters in details | Original values are preserved when parsed |
| `SessionSummaryBuilder` | Known start and end times | Correct duration in milliseconds |
| `SessionSummaryBuilder` | End before start | `IllegalArgumentException` |
| `SessionSummaryBuilder` | Missing required statistics section | `IllegalArgumentException` |
| `ExportCommand` | Destination directory does not exist | Directory and report are created |
| `ExportCommand` | Destination file already exists | Existing content is replaced |
| `CommandInvoker` | Successful command | Future completes successfully |
| `CommandInvoker` | Command fails | Failure is surfaced when retrieving the future result |
| `PDFFormatter` | No compilation attempts | Success rate shown as unavailable |
| `PDFFormatter` | Repeated compilation errors | Frequencies match the supplied events |
| `PDFFormatter` | Generated document | Readable two-page PDF |

Current automated test results and coverage should be linked from the team's testing page. Manual inspection and automated tests provide different kinds of evidence.

## Limitations

- Full-session active and idle times are currently unavailable in the generated summary.
- Editor typing and idle measurements must not be treated as a complete breakdown of session duration.
- A method-definition timeline entry requires a `METHOD_DEFINED` event to be supplied. The demonstration alone does not verify live detection in BlueJ.
- The PDF displays only a limited number of progression events, distinct errors and compilation intervals.
- Long PDF text is shortened.
- Unsupported PDF text characters are replaced with `?`.
- JSON includes the complete supplied event list and full event details.
- `ExportCommand` makes shallow copies of its input collections.
- `ReportExporter` performs synchronous export.
- The background demonstration waits for completion using futures.
- Report files are written relative to the process working directory.
- Reusing an output filename replaces the existing file.
- A failure while saving the second report can leave the first report saved; saving the pair is not transactional.
- A manual BlueJ export menu is not demonstrated by these formatting classes.

## Dependencies

| Dependency | Purpose |
|---|---|
| Gson | JSON serialisation |
| Apache PDFBox | PDF creation |
| Java file APIs | Directory creation and report writing |
| Java time APIs | Timestamps and duration calculations |
| Java concurrency APIs | Background command execution and futures |

External library dependencies are configured in the project's `pom.xml`.

## Related Documentation

- [Wiki Home](Home)
- [Project README](https://github.com/XerzX/SpyJ/blob/main/README.md)
- [Formatting Package Source](https://github.com/XerzX/SpyJ/tree/main/src/main/java/com/spyj/format)