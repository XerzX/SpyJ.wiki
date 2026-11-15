# Formatting and Export Package

**Contributor:** Caitlyn Maharaj  
**Package:** `com.spyj.format`

This package converts recorded telemetry and session statistics into JSON and PDF reports. It also provides commands for saving reports and a demonstration using sample events.

## Contents

- [LogFormatter](#logformatter)
- [JSONFormatter](#jsonformatter)
- [PDFFormatter](#pdfformatter)
- [SessionSummaryBuilder](#sessionsummarybuilder)
- [Command](#command)
- [ExportCommand](#exportcommand)
- [CommandInvoker](#commandinvoker)
- [ReportExporter](#reportexporter)
- [FormattingDemo](#formattingdemo)
- [Design Patterns](#design-patterns)
- [Dependencies](#dependencies)

## LogFormatter

**File:** `src/main/java/com/spyj/format/LogFormatter.java`  
**Author:** Caitlyn Maharaj

Defines the shared interface for report formatters.

Its `format()` method receives a list of telemetry events and a session summary, then returns the report as a byte array.

```java
byte[] format(
    List<TelemetryEvent> events,
    Map<String, Object> sessionSummary
) throws IOException;
```

The interface allows the application to select either JSON or PDF formatting through the same method.

Formatting creates the report content. Saving that content is handled separately.

## JSONFormatter

**File:** `src/main/java/com/spyj/format/JSONFormatter.java`  
**Author:** Caitlyn Maharaj

Implements `LogFormatter` and uses Gson to produce readable JSON.

### Formatting Process

1. Copies the supplied session summary into the report.
2. Converts each event into a map containing its timestamp, type, and details.
3. Adds the complete event list under the `events` field.
4. Serialises the report and returns UTF-8 bytes.

Timestamps are stored as text using `Instant.toString()`.

Pretty printing makes the JSON easier to read. Null values are included so that unavailable information remains visible.

The formatter includes all supplied events and does not write files directly.

## PDFFormatter

**File:** `src/main/java/com/spyj/format/PDFFormatter.java`  
**Author:** Caitlyn Maharaj

Implements `LogFormatter` and uses Apache PDFBox to create a two-page A4 report.

### Page One: Session Summary

The first page includes:

- Session and student identifiers.
- Session start and end times.
- Session duration.
- Active typing time and recorded editor idle time.
- Total, successful, and failed compilations.
- Total runs.
- Compilation success rate.
- Compilation results chart.
- Activity chart.

The compilation success rate is calculated as:

```text
Successful compilations / Total compilations × 100
```

If the required counts are unavailable or no compilations were recorded, the report displays “Not available”.

The compilation chart compares successful and failed compilation counts using the same scale.

The activity chart uses full-session active and idle times when available. Otherwise, it uses active typing time and recorded editor idle time, with a label explaining the limitation.

### Page Two: Progression and Errors

The second page includes:

- Class creation and method definition events.
- An error frequency table.
- Time intervals between compilation completions.

The progression section selects `CLASS_CREATED` and `METHOD_DEFINED` events, sorts them by timestamp, and displays up to nine events.

The error table counts `COMPILE_ERROR` events by their exact error message. Missing messages appear as “Unknown error”.

Up to eight different error messages are displayed in their order of first occurrence. The table is not sorted by frequency.

Compilation intervals are calculated between consecutive `COMPILE_SUCCEEDED` and `COMPILE_FAILED` events after sorting them by timestamp.

The report displays up to three intervals and calculates the average across all available intervals. These values represent time between compilation completions, not the duration of each compilation.

### Text Handling and Limits

Long text is shortened to fit the page. Characters outside the supported printable ASCII range are replaced with `?`.

The PDF provides a limited visual summary. The JSON report retains the complete supplied event list and full event details.

The formatter returns PDF bytes and does not save files directly.

## SessionSummaryBuilder

**File:** `src/main/java/com/spyj/format/SessionSummaryBuilder.java`  
**Author:** Caitlyn Maharaj

Converts statistics from `StatsTracker` into the field names used by the report formatters.

The `build()` method receives:

- A statistics tracker.
- A session identifier.
- A student identifier.
- The session start time.
- The session end time.

It reads the compilation, execution, and editor interaction statistics and creates a summary map.

### Summary Fields

| Field | Meaning |
|---|---|
| `session_id` | Identifier supplied for the session |
| `student_id` | Identifier supplied for the student |
| `start_time` | Session start time as text |
| `end_time` | Session end time as text |
| `session_duration` | Time between start and end, in milliseconds |
| `active_time` | Full-session active time; currently unavailable |
| `idle_time` | Full-session idle time; currently unavailable |
| `active_typing_time` | Active typing time recorded by the tracker |
| `recorded_editor_idle_time` | Editor idle time recorded by the tracker |
| `total_compilations` | Total compilation count |
| `successful_compilations` | Successful compilation count |
| `failed_compilations` | Failed compilation count |
| `total_runs` | Recorded execution count |

Full-session `active_time` and `idle_time` are set to `null`. Editor activity measurements are reported separately because they do not necessarily account for the entire session.

The builder rejects an end time earlier than the start time. It also checks that the required statistics sections exist and contain maps.

## Command

**File:** `src/main/java/com/spyj/format/Command.java`  
**Author:** Caitlyn Maharaj

Defines an operation that can be executed through a shared interface.

```java
void execute() throws IOException;
```

This interface is used by export commands. An `IOException` can be passed to the caller if report generation or file writing fails.

## ExportCommand

**File:** `src/main/java/com/spyj/format/ExportCommand.java`  
**Author:** Caitlyn Maharaj

Represents an instruction to format and save one report.

Its constructor receives:

- The selected formatter.
- The telemetry events.
- The session summary.
- The destination path.

The event list and summary map are copied when the command is created. These are shallow copies, so nested objects are not duplicated.

### Execution Process

1. Calls the selected formatter to create report bytes.
2. Creates the destination folder if necessary.
3. Writes the bytes to the destination file.

An existing file at the destination is replaced.

The same command class supports JSON and PDF by accepting different implementations of `LogFormatter`.

## CommandInvoker

**File:** `src/main/java/com/spyj/format/CommandInvoker.java`  
**Author:** Caitlyn Maharaj

Runs submitted commands using a single-thread executor.

Its `submit()` method accepts a `Command` and returns a `Future<Void>`.

The future allows the caller to wait for completion and detect an execution failure. Commands submitted to the single worker are executed one at a time.

The class implements `AutoCloseable`. Closing it shuts down the executor and waits for submitted work to finish.

In the demonstration, calls to `Future.get()` wait for each export to finish before printing its saved-file message.

## ReportExporter

**File:** `src/main/java/com/spyj/format/ReportExporter.java`  
**Author:** Caitlyn Maharaj

Coordinates the creation and saving of both session reports.

### Export Process

1. Retrieves recorded events from `EventStore`.
2. Builds the session summary using `SessionSummaryBuilder`.
3. Creates JSON and PDF content using the formatters.
4. Creates the report directory if needed.
5. Saves both reports and prints their locations.

Reports are written to:

```text
target/reports/<session-id>.json
target/reports/<session-id>.pdf
```

These paths are relative to the application's working directory.

`ReportExporter` performs its export synchronously. It does not use `CommandInvoker`.

The extension calls this exporter during shutdown to save the collected session data.

## FormattingDemo

**File:** `src/main/java/com/spyj/format/FormattingDemo.java`  
**Author:** Caitlyn Maharaj

Demonstrates the formatting and export components using controlled sample events.

The sample includes:

- A class creation event.
- A method definition event.
- An editor typing burst.
- An editor idle event.
- Repeated and different compilation errors.
- Failed and successful compilation events.

The demonstration uses a fixed 60-second session and controlled event timestamps.

Each event is passed directly to `EventStore` and `StatsTracker`. The summary builder then converts the tracked statistics into report fields.

JSON and PDF export commands are submitted through `CommandInvoker`, and the demonstration waits for the exports to finish.

### Output Files

```text
target/sample-report.json
target/sample-report.pdf
```

### Running the Demonstration

Open `FormattingDemo.java` in the IDE and run its `main()` method.

After execution, open the generated JSON and PDF files in the `target` directory.

This demonstration checks sample report generation. It is not an automated JUnit test or a complete test of the extension running inside BlueJ.

## Design Patterns

| Pattern | Classes | Purpose |
|---|---|---|
| Strategy | `LogFormatter`, `JSONFormatter`, `PDFFormatter` | Allows report formats to be selected through a shared interface |
| Command | `Command`, `ExportCommand`, `CommandInvoker` | Represents export work as commands that can be submitted for execution |

`SessionSummaryBuilder` prepares the report data, while `ReportExporter` coordinates the export of both report formats.

## Dependencies

- **Gson:** Converts report data into JSON.
- **Apache PDFBox:** Creates the PDF report.
- **Java file APIs:** Create directories and write report files.
- **Java concurrency APIs:** Execute submitted export commands.

External dependencies are configured in the project's `pom.xml`.