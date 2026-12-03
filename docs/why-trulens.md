# Why TruLens? Choosing between telemetry and evaluation

**Use OpenTelemetry (OTel) to record what happened. Use an evaluator to
decide whether it was good enough for the task.** TruLens connects those
jobs: it records an application's execution, selects evidence from it, runs
grading functions, and connects their results back to the run. Its value is
not that it can ingest a number. It helps you *produce and explain* a useful
number. You don't need it for every goal.

## Example: the tool succeeded, but the agent failed

A user asks about order **123**. The agent calls the order lookup tool with
**132**, gets a successful response in 150 ms, and replies that order 123
has shipped. Consider three questions about that same run:

| Question | Evidence needed | Simplest useful check |
|---|---|---|
| Was the service healthy? | Tool status, latency, errors | OTel instrumentation and a backend. The call succeeded. |
| Did it look up the requested order? | Requested ID and actual tool argument | Compare the two IDs in code. The check fails; no judge needed. |
| Was the agent's decision and reply justified? | User intent, available tools, actual arguments, tool result and final reply | Evaluate the trace. Tool **selection** can pass while tool **calling** and **logical consistency** score poorly. |

OTel can carry all three results. Its
[`gen_ai.evaluation.result` event](https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/gen-ai-events.md)
(still in *Development* status) defines a way to **report** a verdict: a
metric name plus a score value, label or explanation. It doesn't define which
order ID is correct, choose a rubric, or call a judge. In an OTel-only design,
your code or your observability vendor supplies that logic. In a TruLens
design, a
[metric definition](metric-definitions.md) binds recorded evidence to a
built-in evaluator or your own callable. Neither approach can grade a tool
argument you never recorded.

## Choose by goal

| My goal | What TruLens adds | When a simpler approach is enough |
|---|---|---|
| **Operate a service:** track errors, latency, token usage and cost | AI-specific spans can put operational signals in the context of a request. | If dashboards and alerts are the whole goal, use your existing OTel instrumentation and backend. |
| **Debug an individual answer** | Follow one record from question through retrieved passages or tool calls to the final answer; inspect the evidence behind each grade. | A trace viewer alone is often enough for manual investigation. |
| **Enforce an exact business rule** | Bind a deterministic check to the same trace as other quality scores. | Use an assertion or validator for ID equality, schema conformance, or numeric bounds. Don't pay a judge for an exact comparison. |
| **Find why RAG answers are poor** | Context relevance grades retrieval; groundedness checks support in the retrieved text; answer relevance checks the reply against the question. A good answer can hide noisy retrieval. | If you have labeled relevant documents and only care about ranking, start with precision/recall at *k*. |
| **Evaluate a tool-using or planning agent** | Judge selection, invocation, tool quality, execution efficiency and consistency separately. Compare the plan with actions when an explicit plan exists. | For a workflow with a fixed, known sequence, assert the expected calls and arguments directly. |
| **Evaluate a conversation or outcome** | Group turns by conversation to assess goal accuracy, role adherence, or satisfaction of individual requirements. This can catch failures no single turn reveals. | If success has an authoritative signal, such as a confirmed booking, check that signal first. |
| **Compare versions before release** | Run the same tasks and evaluators against candidate and baseline; use the leaderboard to spot changes and individual records to explain them. | A small fixture set and CI tests suffice for deterministic regressions. |
| **Monitor quality after release** | Evaluate recorded runs, look for recurring failure modes, and turn representative failures into regression cases. | If your backend already runs equivalent evaluations, reuse it rather than grading twice. |
| **Block an unacceptable result at runtime** | Use [guardrails](component_guides/runtime_evaluation/guardrails.md) to block an input or output, or filter retrieved contexts, when a metric crosses a threshold. A guardrail metric must return a plain score, not reasons. | Prefer deterministic validation for hard constraints. An asynchronous score cannot block an answer already sent. |
| **Keep an existing observability or experiment platform** | Export telemetry via [OTLP](otel/index.md), or use supported [TruLens scorers in MLflow](component_guides/evaluation/mlflow.md). | To forward results you already compute, emit them from your existing pipeline. |

**Export is not the same as evaluation.** TruLens's built-in OTLP mode
(`TruSession(otel_exporter="otlp")`) replaces the TruLens database span
exporter; it is not automatic dual-write. A dashboard or evaluator that reads spans from the TruLens
database won't see those exported runs there. Decide where evaluation runs
and where results live before changing exporters.

## Evaluation libraries and platforms for enterprise teams

There is no reliable universal ranking of enterprise adoption. The shortlist
below distinguishes **libraries you can call from code** from **platforms with
evaluation SDKs**. A customer case documents a particular deployment; an
integration documents availability, not adoption by every customer.

| Option | Kind and reason to consider it | Evidence or example |
|---|---|---|
| [TruLens](metric-definitions.md) | Evaluation library that connects scores to recorded app and agent steps. Useful when you need to distinguish a poor tool choice from a correct tool called with the wrong arguments. | The [MLflow integration](component_guides/evaluation/mlflow.md) shows how to run TruLens RAG and agent scorers in an existing evaluation workflow. |
| [Ragas](https://docs.ragas.io/) | Evaluation library. Useful when the unit of analysis is a RAG dataset and you need retrieval precision/recall and answer faithfulness. | [AWS and Tealium](https://aws.amazon.com/blogs/machine-learning/how-tealium-built-a-chatbot-evaluation-platform-with-ragas-and-auto-instruct-using-aws-generative-ai-services/) describe using Ragas to evaluate a chatbot's retriever and answers on Bedrock. |
| [DeepEval](https://github.com/confident-ai/deepeval) | Code-first evaluation framework. Consider it when developers want test cases, pass/fail thresholds, and RAG or agent checks in CI. | [MLflow's scorer integration](https://mlflow.github.io/mlflow-website/blog/third-party-scorers/) shows how to reuse DeepEval metrics without moving every experiment to a new platform. |
| [Arize Phoenix Evals](https://github.com/Arize-ai/phoenix) | Evaluator library in the Phoenix observability ecosystem. Useful for applying judges such as relevance or hallucination checks to trace or dataset examples. | [Azure Databricks' third-party scorer guide](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/third-party-scorers/) documents Phoenix alongside other evaluator libraries. |
| [MLflow GenAI](https://mlflow.org/docs/latest/genai/) | Experiment and evaluation platform with a scorer API. Consider it if MLflow is already the system of record for datasets, runs and comparisons. | [TruLens integration](component_guides/evaluation/mlflow.md): keep the experiment runner and bring in selected RAG or agent scorers. The tools need not be alternatives. |
| [Microsoft Foundry evaluators](https://learn.microsoft.com/en-us/azure/foundry/concepts/evaluation-evaluators/agent-evaluators) | Microsoft evaluation tooling. For Azure-based agents, compare its task adherence, tool selection and tool-input checks with the evidence your agent emits. | The [SDK guide](https://learn.microsoft.com/en-us/azure/foundry-classic/how-to/develop/agent-evaluate-sdk) shows the required messages and tool definitions. Check the API generation and service requirements; the agent framework itself isn't the evaluator. |
| [LangSmith](https://docs.langchain.com/langsmith/evaluation) | Platform and SDK for dataset experiments, trace review and online evaluations. Useful when production traces need to become regression cases shared across a team. | [Numan's customer story](https://www.langchain.com/blog/how-numan-built-an-eval-first-ai-health-coach-with-langgraph-and-langsmith) describes an evaluation-first health coach built with LangGraph and LangSmith. |
| [Braintrust](https://www.braintrust.dev/) | Evaluation platform and SDK for shared datasets, scorers and experiment comparisons. Consider it when product and engineering teams need a common review workflow. | [Notion's customer story](https://www.braintrust.dev/customers/notion) describes converting failures observed in traces into regression evaluations for Notion AI. |

## Strengths and weaknesses by tool

These are trade-offs for particular workloads, not overall rankings. A
weakness here means work the team still has to do or a cost it takes on,
not necessarily a missing feature.

| Tool | Strength: when it helps most | Weakness or trade-off |
|---|---|---|
| **TruLens** | Selectors let you grade the retrieved passages, tool calls and final answer from the same run separately. This helps diagnose *which step* failed. | Diagnosis depends on instrumentation. If the trace contains only the final answer, a tool-calling evaluator cannot tell which argument was wrong. Capturing and labeling that evidence is extra work for a custom agent. |
| **Ragas** | Context precision, context recall and faithfulness separate retrieval failures from unsupported generation. Useful when tuning a retriever on a repeatable dataset. | The dataset must contain what each metric needs. For example, reference-based context recall needs a reference; questions and final answers alone are insufficient. Building and maintaining those references can dominate the effort. |
| **DeepEval** | Test cases and thresholds make quality requirements executable in CI. A failing case gives a developer a concrete regression to investigate. | A pass/fail test backed by an LLM judge is not as repeatable as an ordinary unit test. Borderline scores can change the release decision; calibrate thresholds and budget for judge calls. |
| **Arize Phoenix Evals** | Apply evaluators to selected trace examples: for instance, score retrieved passages for relevance and inspect the spans with low scores in Phoenix. | A span is not automatically an evaluation example. Teams with custom trace attributes must map them to evaluator inputs; a span-level relevance score alone does not establish that the overall task succeeded. |
| **MLflow GenAI** | Compare baseline and candidate runs on the same dataset while mixing custom, built-in and third-party scorers. Especially useful when MLflow already tracks experiments. | A common runner does not give different scorers a common meaning. Replacing a judge or changing its rubric can break comparisons with historical runs; pin scorer configurations alongside the app version. |
| **Microsoft Foundry evaluators** | Ready-made agent checks distinguish tool selection, argument accuracy and task adherence. A natural fit when an Azure team already captures messages and tool definitions. | Generic OTel spans are not necessarily valid evaluator inputs. Check the required message/tool schema, supported SDK generation and model deployment for each evaluator before committing to the integration. |
| **LangSmith** | Turn a problematic production trace into a dataset example, then test a fix against it alongside past failures. Useful when reviewers and developers share that workflow. | If another backend already owns production traces, decide what to copy into the evaluation dataset, how to redact it, and which system owns review history. A second review workflow may not pay off for a few CI assertions. |
| **Braintrust** | Shared datasets and scored experiments let reviewers compare two versions on the *same cases* and inspect disagreements before rollout. | The comparison is only as representative as the cases and scoring rules. Teams still need to curate failures, label ambiguous examples and agree on release criteria; the platform does not supply their definition of success. |

## How to decide on your own workload

Start with a small set of real tasks and known failures. For a tool-using
agent, include a wrong argument, a tool outage, and a plausible answer
unsupported by the tool result. Use an exact check for the argument and a
trace-based evaluator for the unsupported answer. **Does the evaluator
identify the right failure, and can a reviewer see why?** Compare grades
against human judgments before making them release gates; see
[judge alignment](component_guides/evaluation/llm_judge_alignment.md).

Also check **data access** (which prompts, arguments and results leave your
boundary), **cost and latency** (offline sampling versus blocking every
request), and **portability** (whether you can reuse your traces, datasets
and scores). If OTel plus a few assertions answers your questions, stop
there. Choose TruLens when maintaining the evidence selection, rubrics,
scoring and run-by-run diagnosis yourself is the harder problem.
