# Architecture decision records

An [architecture
decision](https://cloud.google.com/architecture/architecture-decision-records)
is a software design choice that evaluates:

-   a functional requirement (features).
-   a non-functional requirement (technologies, methodologies, libraries).

The purpose is to understand the reasons behind the current architecture, so
they can be carried-on or re-visited in the future.

## Initial idea

**Problem Context: Workflow Test CLI for Step-Level Status Tracking**

The goal is to build a CLI tool (in Dart, Node.js, or Go) that enables
granular management of a test workflow, conceptually similar to Cucumber but
focused on runtime event logging and step tracking. Each invocation of the
CLI represents a discrete event (e.g., step start, step end) which is
recorded in a SQL database.

**Core Problem**

Enable structured test suite tracking via CLI commands that log workflow
events (suite, test, step) with rich metadata into a SQL database. The CLI
must support flexible configuration profiles (e.g., local, AWS) and ensure
immutability of records, with no support for deletions. The primary function
is structured insertion and update of workflow data for diagnosis,
monitoring, and reporting.

**Use Cases**

-   Start a new test suite or test and log a step with contextual data
    (title, actors, importance).
-   Display all steps for a given session ID, optionally filtering by
    status or failure.
-   Produce Cucumber or JUnit compatible output for CI/CD pipelines.
-   Identify failed steps and the actor relationships where the failure
    occurred.
-   Track retries, durations, and custom status labels for each step.
-   Enable developers or QA teams to log manual or automated test progress.
-   Extract historical trends or performance metrics based on long-term
    data retention.
-   Use in live diagnosis scenarios to track real-time test execution or
    smoke testing results.

**Edge Cases**

-   Missing or invalid session UUIDs should not crash the CLI.
-   Concurrent writes from multiple CLI instances must be handled by the DB
    (e.g., via transaction locking).
-   CLI usage with invalid profile configurations should provide meaningful
    errors.
-   Duplicate steps or retries should be distinctly recorded with updated
    metadata.
-   Users may pass free text for status (e.g., "running", "retrying",
    "completed")—the CLI should not enforce status vocabularies.
-   Inconsistent use of `from-actor` and `to-actor` fields should still
    allow valid recording.

**Limitations**

-   CLI is strictly append/update-only; no support for deleting records.
-   CLI is not responsible for defining or managing test logic, only for
    logging workflow metadata.
-   Profile management does not include secrets management or credential
    handling.
-   The CLI will not include step deduplication logic; all inputs are
    logged as provided.
-   No support for non-SQL storage backends.
-   Database schema migrations or setup are out of scope for CLI execution.
-   The tool does not attempt to enforce test correctness or
    success/failure criteria beyond recorded statuses.

**Examples of CLI Calls**

-   Log a step:
    `step log --title "save document" --level h2 --rank 4 --importance high --project green-field --from-actor browser --to-actor server --session 1234-5678 --status done --retry 2 --duration "10 ms"`

-   Display all steps:
    `step show --session 1234-5678`

-   Extract failed steps:
    `step show --session 1234-5678 --status failed`

-   Generate report:
    `step report --session 1234-5678 --format cucumber`
