---
title: TruLens architecture
description: How TruLens records AI applications, evaluates their traces, and makes results available for debugging and comparison.
---

An incorrect answer from a retrieval-augmented generation (RAG) app does not
tell you whether the retriever found the wrong passages or the model ignored
good ones. TruLens records the steps of an invocation and lets you score each
step using the evidence it produced. The application still owns retrieval,
model calls, and the answer returned to its caller.

## Black-box view

```mermaid
flowchart LR
    Caller -->|Question| App["Your AI application"]
    App -->|Answer| Caller
    App -->|Instrumented calls and results| TL["TruLens"]
    Dev["Developer"] -->|App version and metric definitions| TL
    TL <-->|Selected evidence and judgment| Judge["Optional judge model"]
    TL -->|Traces and scores| Reader["Developer or CI check"]
```

TruLens is a Python library, not a proxy that every request must pass through.
Tracing works without a judge. A metric can use a local Python function or
call a model through a provider; the judge need not be the model under test.

## System components

```mermaid
flowchart TD
    S["TruSession"] -->|Configures| P["OpenTelemetry span processor and exporter"]
    S -->|Supplies connector| R["App recorder: framework adapter or TruApp"]
    R -->|Spans from instrumented calls| P
    P -->|Default: span events| C["DBConnector"]
    C <--> DB[("Database: SQLite by default")]
    C -->|Recorded events| E["Evaluator: selectors and metric functions"]
    E -->|Evaluation spans| P
    E <-->|Optional model calls| J["Judge provider"]
    C -->|Records and aggregates via session| UI["Python queries or Streamlit dashboard"]
    P -.->|Alternative export| O["External OTLP collector"]
```

* `TruSession` configures storage and tracing. Its `App` factory selects a
  recorder such as `TruChain`, `TruGraph`, or `TruLlama`. For custom Python
  apps, `TruApp` and `@instrument` identify the methods and attributes to
  capture. All use the same [span conventions](otel/semantic_conventions.md).
* The default exporter converts each completed TruLens span into an event and
  writes batches through `DBConnector`. The default connector uses SQLAlchemy
  with SQLite; PostgreSQL and a separate Snowflake connector are also
  supported. Selecting the OpenTelemetry Protocol (OTLP) exporter sends spans
  to the collector **instead of** the default database exporter. By itself,
  this does not populate the connector that the local evaluator and dashboard
  read.
* A `Metric` pairs a scoring function with selectors that map recorded
  attributes to its arguments. The feedback package resolves those selectors,
  calls the function, and aggregates multiple scores when configured. The
  dashboard reads the results; it does not need to rerun the app to show them.

## Data flow: one question to one groundedness score

The sequence shows the default, database-backed OpenTelemetry path. Export
is batched, so returning an answer does not mean its score is ready.

```mermaid
sequenceDiagram
    participant User as Caller
    participant App as Instrumented RAG app
    participant SDK as OTel processor and exporter
    participant DB as Connector and database
    participant Eval as Evaluator
    User->>App: Ask a question inside the recording context
    App->>SDK: Finish retrieval span with retrieved passages
    App->>SDK: Finish record root with question and answer
    App-->>User: Return the answer
    SDK->>DB: Write completed spans as events in batches
    Eval->>DB: Request events for the app version and record
    DB-->>Eval: Root and child spans
    Eval->>Eval: Score the answer against the selected passages
    Eval->>SDK: Emit evaluation spans with score or error
    SDK->>DB: Persist evaluation events for later queries
```

A **record** represents one app invocation. Its `RECORD_ROOT` span carries the
main input and output (or error); trace, span, and parent IDs describe the
call tree. The record ID associates evaluation results with that invocation.
For groundedness, the evaluator takes the answer from the root and the
passages from `RETRIEVAL` spans. If the recorder never captured the passages,
a selector cannot recover them from the answer. The resulting `EVAL_ROOT`
identifies the metric and holds its score or error.

The recorder normally starts a background evaluator. For explicit evaluation,
`App.compute_feedbacks()` reads events for the app name and version, or
accepts supplied events. `TRULENS_OTEL_TRACING=0` or `false` selects the older
record/feedback path; it does not produce the spans shown above.

## Supported scenarios

* **Diagnose a RAG failure.** [The RAG triad](getting_started/core_concepts/rag_triad.md)
  tests three different relationships: question to passages (context
  relevance), passages to answer (groundedness), and question to answer
  (answer relevance). A grounded answer can still be irrelevant.
* **Inspect agents and conversations.** Evaluate a [tool choice](component_guides/evaluation/agentic_evaluations.md)
  within a single trace, or group multiple invocations by
  [`conversation_id`](component_guides/instrumentation/conversation_evaluation.md)
  to score a conversation rather than each turn in isolation.
* **Compare versions on the same inputs.** A [batch run](component_guides/evaluation/batch_evaluation.md)
  can invoke an app on dataset rows or ingest existing logs without invoking
  it. Compare results by app version in Python or the dashboard.
* **Act before returning an answer.** An explicit [runtime guardrail](component_guides/runtime_evaluation/guardrails.md)
  can filter retrieved documents by score before generation. Unlike background
  evaluation, this changes what the app does on the request path.

## Where to read the implementation

Start in `src/core/trulens/core/session.py` (`TruSession.App`) and `app.py`
(`App.__enter__` and `compute_feedbacks`). Follow one span through
`src/core/trulens/experimental/otel_tracing/core/exporter/connector.py`
(`TruLensOtelSpanExporter.export`), then one score through
`src/feedback/trulens/feedback/computer.py` (`compute_feedback_by_span_group`).
`src/dashboard/trulens/dashboard/tabs/Records.py` shows how stored results
reach the user.
