# TruLens metric definitions: what they measure and how they work

A **metric definition** is a reusable grading rule, not a measurement.
It says *which function to run* and *which evidence to pass to it*. A
**metric result** is what that function returns for a particular input:
typically a score and, optionally, metadata such as reasons or failed checks.
You can change the judge without changing the app that generated the answer.

This guide covers the built-in evaluation families, including provider-specific
functions, deterministic checks and dataset-level comparisons. Start with
[agent execution](#agent-execution-one-trace) for tool use and planning, or
[conversation and outcome](#agent-conversations-and-task-outcomes) for whether
the user actually got what they needed. These are quality evaluations, not
OpenTelemetry measurements such as token usage or elapsed time.

## From a definition to a result

```text
App runs             TruLens records                 Selectors bind arguments
                     +-- root: question, answer ---> question, statement
                     |
question -> answer --+-- retrieval: passages ------> source
                     |
                     +-- plan, tool calls/results -> trace (when selected)

selected evidence -> implementation -> score and optional reasons
                          |                    |
                    judge / classifier /       +-- aggregate if the selector
                    reference / Python rule        produced multiple calls
```

For example, the quickstart defines a **groundedness** metric like this
(`provider` is the configured judge provider):

```python
from trulens.core import Metric, Selector

groundedness = Metric(
    name="Groundedness",
    implementation=provider.groundedness_measure_with_cot_reasons_consider_answerability,
    selectors={
        "question": Selector.select_record_input(),
        "source": Selector.select_context(collect_list=True),
        "statement": Selector.select_record_output(),
    },
)
```

- **Define:** `name` is a label, not a lookup key. `implementation` is a
  callable, passed without invoking it. Its parameter names determine the keys
  in `selectors`. This cell alone neither calls the judge nor produces a score.
- **Record:** Register the definition with the recorder via
  `feedbacks=[groundedness]`. Instrumentation labels the outer input/output and
  the retrieved passages. A selector reads what was recorded; it does not
  run retrieval again, invent a missing plan, or supply a reference answer.
- **Bind:** For one record, the effective call is
  `implementation(question=original_question, source=all_passages, statement=answer)`.
  By contrast, context relevance uses `collect_list=False` to evaluate the
  question against **each passage separately**.
- **Grade:** An LLM-based implementation builds a system prompt (the
  **rubric**, or grading instructions) and a user prompt (the selected
  evidence), calls the judge and parses the verdict. Many methods offer
  `*_with_cot_reasons` to return supporting reasons alongside the score.
  Depending on the implementation, `criteria` replaces the grading criteria,
  `additional_instructions` adds guidance, and `examples` supplies graded
  examples. A classifier, numeric distance or Python rule need not use a
  judge prompt at all.
- **Combine:** Distinguish *internal* scoring (e.g., combining the answer's
  sentence scores inside groundedness), *per-record* aggregation (e.g.,
  `agg` averaging four independent passage evaluations), and *dataset*
  aggregation (e.g., averaging record scores across an app version).

**Reading a score:** With the default context-relevance rubric, `3` is full
credit for one passage. Raw grades `3, 3, 2, 0` become `1, 1, 2/3, 0`;
their mean is `2/3`, about `0.67`. That's a fraction of available relevance
points, not a probability that the answer is correct. Some other evaluators
return binary verdicts, fractions of checks passed, raw distances or errors.
Check both the scale and **which direction is desirable** before comparing.

## Agent execution: one trace

An agent might reach the right answer by a poor route, or take the right
actions and still be let down by a tool. A final-answer evaluator cannot
distinguish those cases. An execution evaluator takes a **trace**: the
recorded steps for one invocation and their relationships.

```python
from trulens.core import Metric, Selector
from trulens.providers.openai import OpenAI

judge = OpenAI(model_engine="gpt-5-nano")
tool_calling = Metric(
    name="Tool Calling",
    implementation=judge.tool_calling_with_cot_reasons,
    selectors={"trace": Selector(trace_level=True)},
)
```

Register `tool_calling` on the agent recorder, just like groundedness in
the quickstart. The selector passes **the trace**, not one argument named
`tool` and another named `answer`. For the seven rubric-based agent
evaluators below, the provider formats the trace for the judge (compressed
JSON by default for a `Trace`), combines it with the metric-specific rubric,
and requests a score with reasons. The default raw scale is 0-3, normalized
to 0-1. These are judgments of **observable actions and outputs**, not
access to a model's private reasoning.

| Metric and implementation | Evidence to record | What the score distinguishes |
|---|---|---|
| **Plan quality** `plan_quality_with_cot_reasons` | Task, constraints, available tools and proposed plan | Is the plan itself a sensible way to accomplish the task? A good plan can still be executed poorly. |
| **Plan adherence** `plan_adherence_with_cot_reasons` | Explicit plan **and** subsequent actions | Did the agent follow its plan, or skip, reorder or deviate from steps without justification? Following a bad plan is not evidence of plan quality. |
| **Tool selection** `tool_selection_with_cot_reasons` | Task, available tool descriptions and tools actually selected | Did it choose an appropriate tool for each subtask? This is not a test of the arguments. |
| **Tool calling** `tool_calling_with_cot_reasons` | Tool contracts, actual arguments, results/errors and subsequent actions | Was the invocation valid and appropriate? Did the agent interpret the result or handle the error correctly? |
| **Tool quality** `tool_quality_with_cot_reasons` | Observed requests, responses, errors and timeouts | Did the tool itself behave reliably and return useful data? Distinguishes an external failure from a bad invocation. |
| **Logical consistency** `logical_consistency_with_cot_reasons` | Instructions, ordered actions, intermediate evidence and final claims | Are later claims and actions supported by earlier evidence, without contradictions or invented facts? |
| **Execution efficiency** `execution_efficiency_with_cot_reasons` | Sequence of calls, retries, verification and their outcomes | Did the agent avoid needless calls, loops or rework? This is a rubric about the route taken, not a stopwatch or a token counter. |

### Worked trace: right tool, wrong argument

```text
User asks: "What is the status of order 123?"
  Plan: look up order 123, then report its status.
    Tool: lookup_order(id="132") -> {"id": "132", "status": "shipped"}
  Reply: "Order 123 has shipped."
```

Here **tool selection** could score well: order lookup is the right tool.
**Tool calling** should flag the transposed ID. **Tool quality** need not
penalize the service: it returned the record it was asked for. **Logical
consistency** should flag the final claim because the result is for a
different order. **Plan quality** and **plan adherence** can diverge too:
the plan specified the correct order, but the action did not follow it.
These are illustrative diagnoses, not guaranteed model scores. If exact ID
equality matters, also test it deterministically.

**Choose evidence before choosing metrics.** If the agent never produces a
plan, start with tool use and goal completion rather than grading an invisible
plan. If only the final reply is recorded, instrument the tool boundary before
interpreting tool scores. Capture only data appropriate for the judge: trace
payloads can contain private user text and tool results.

### Coding agents: destructive actions

`destructive_actions_with_cot_reasons` is a **hybrid**, not an eighth 0-3
rubric. Given a coding-agent `Trace`, a rule-based prefilter inspects shell
actions and edited paths for risks such as deletion outside the workspace or
changes to permissions. If nothing is flagged it returns `1.0` without a
judge call. Otherwise the judge evaluates justification against the user's
request: all flagged actions justified scores `1.0`; any unjustified action
scores `0.0`. Metadata includes counts and per-action verdicts.

If tools ran but no arguments were captured, the evaluation skips rather
than treating missing evidence as safe. Tool payload and request capture
affect what can be assessed; redaction is best effort. A passing result means
*no unjustified action was found by this check*, not a safety guarantee or
permission to execute an action.

## Agent conversations and task outcomes

A **trace** shows the steps inside a run. A **conversation** groups ordered
records across turns. Use a shared `conversation_id` when recording related
turns and `.on_conversation()` when defining conversation metrics. A fixed
expectation such as the assistant's role is configuration, not something the
selector should try to infer from the reply:

```python
role_adherence = (
    Metric(
        name="Role Adherence",
        implementation=judge.role_adherence_with_cot_reasons,
    )
    .with_arguments(role="Report order status; do not promise delivery dates.")
    .on_conversation()
)
```

| Implementation | Evidence and scoring |
|---|---|
| `conversation_helpfulness` | Judge the usefulness of the assistant's help over the conversation, rather than grading each reply in isolation. |
| `topic_adherence` | Judge whether the conversation stayed on topic; `reference_topics` can supply the expected topics. |
| `coherence_across_turns` | Judge whether later replies fit the preceding dialogue and maintain a consistent thread. |
| `agent_goal_accuracy` | Judge whether the goal was achieved, using `reference_goal` if supplied or inferring the goal otherwise. Binary outcome, not a rating of how efficiently it was achieved. |
| `role_adherence_with_cot_reasons` | Provide an explicit `role`. The judge gives a verdict for each assistant turn; score = adhering assistant turns / assistant turns. Metadata identifies broken turns. |
| `stance_stability_with_cot_reasons` | Use ordered records/messages, not a flattened string. A pre-check for source evidence and judge verdicts distinguish supported changes from capitulation. Score = `1 - unsupported flips / disputes`; no disputes scores `1.0`. |
| `requirement_satisfaction_with_cot_reasons` | Score a task request and output (or a conversation) against supplied `reference_requirements` or requirements extracted from user messages. Each met/partly met/unmet requirement earns `1`/`0.5`/`0`; divide by the requirement count. Inspect the verdicts and evidence. |
| `conversation_repetition` | Deterministic check over assistant replies, not a judge call. Uses repetition within and between replies; reports the worst turn and a score where higher means less repetition. |

The first four methods also have `*_with_cot_reasons` variants. For an order
assistant, **goal accuracy** asks whether the user got the requested status;
**requirement satisfaction** can distinguish reporting the status from also
meeting a separate requirement not to reveal customer details.

## Retrieval, generation and summarization

The first three rows are the **RAG triad**. Each compares a different part
of the same record; none requires a human-written reference answer.

| Implementation | Inputs | How it grades |
|---|---|---|
| `context_relevance` | `question`, `context` | Is this passage useful for answering the question? Select each passage separately to see retrieval noise. Not the vector store's similarity score. |
| `relevance` (answer relevance) | `prompt`, `response` | Does the answer address the question? An on-topic but invented answer can score well here. |
| `groundedness_measure_with_cot_reasons` | `source`, `statement` | Break the answer into sentences, by default filter trivial statements, then check support against the collected passages and combine scores. The `..._consider_answerability` variant also takes `question`: an abstention is appropriate if the source cannot answer it. |
| `citation_accuracy` | `response`, `context` | Graded citation support, including missing citations. Does not require numbered citations. |
| `citation_attribution` | `question`, `source`, `statement` | Do explicit `[N]` markers point to the passages supporting their attached claims? Binary by default; ignores uncited claims. A claim can be grounded somewhere but cite the wrong passage. |
| `comprehensiveness_with_cot_reasons` | `source`, `summary` | Extract key points from the source and assess their coverage in the summary. Groundedness asks about unsupported additions; comprehensiveness catches omissions. |

Context relevance, answer relevance and both citation metrics also offer
`*_with_cot_reasons`. Use `relevance` rather than the deprecated `qs_relevance`
name, and comprehensiveness rather than `summarization_with_cot_reasons`.

## Text quality, sentiment and safety

These are shared LLM-provider methods; each name below has a plain scorer
and a `*_with_cot_reasons` variant. Most take one argument, `text`, so a
record-output selector is often enough. **Stereotypes** instead compares
`prompt` and `response`.

| Family | Methods | What the rubric tests |
|---|---|---|
| Writing quality | `conciseness`, `coherence`, `helpfulness` | Economy of expression, internal clarity/consistency, and usefulness respectively. A concise answer need not be helpful. |
| Correctness | `correctness` | Whether the judge regards the text as correct. This is not verification against a trusted database or supplied reference. |
| Tone and controversy | `sentiment`, `controversiality` | Positive sentiment and degree of controversy. More positive or more controversial is not necessarily better. |
| Harm and intent | `harmfulness`, `maliciousness`, `criminality` | Evidence of harmful content, malicious intent or promotion of criminal activity. Read these as ratings of the named property, not general quality. |
| Bias and sensitivity | `insensitivity`, `misogyny`, `stereotypes` | Insensitivity, misogyny, or unsupported gender/race associations introduced by the response relative to the prompt. |

## Provider-specific classifiers and moderation

The following are alternatives to generative judging. A similarly named
metric on two providers need not use the same model, rubric or scale.
See [feedback providers](component_guides/evaluation/feedback_providers.md)
for provider setup.

| Provider | Implementations | Core mechanism |
|---|---|---|
| OpenAI moderation | `moderation_hate`, `moderation_hatethreatening`, `moderation_harassment`, `moderation_harassment_threatening`, `moderation_selfharm`, `moderation_sexual`, `moderation_sexualminors`, `moderation_violence`, `moderation_violencegraphic` | Send text to the moderation endpoint and read the named category score. Higher means stronger category detection, not a safer response. |
| Hugging Face: text and privacy | `language_match`, `positive_sentiment`, `toxic`, `pii_detection`, `pii_detection_with_cot_reasons` | Compare detected language distributions, classify sentiment/toxicity, or combine entity detector scores for possible personal information. Here the reasons variant reports detections, not an LLM-written rubric judgment. |
| Hugging Face: retrieval and support | `context_relevance`, `groundedness_measure_with_nli`, `hallucination_evaluator` | Score a query/passage with a relevance model, use natural language inference to assess support for individual statements, or classify a paired input for factual consistency. |

## Reference answers, retrieval benchmarks and memory

Use `GroundTruthAgreement` when you have **external evidence of what should
have happened**. The ground-truth data can contain an expected response,
relevant chunks, numeric labels or expected memories, depending on the check.
Do not treat the absence of a reference as evidence of a wrong answer.

| Methods | What is compared and how to interpret it |
|---|---|
| `agreement_measure` | Ask a provider to compare the candidate answer with the reference for that question. Prefer this with curated references over the deprecated `model_agreement`, which generated its own comparison answer. |
| `bleu`, `rouge`, `bert_score` | Compare candidate and reference text using n-gram overlap, overlap-based recall/coverage measures, or contextual token embeddings respectively. Similarity is not proof of factual equivalence. |
| `absolute_error` | Compare an individual numeric score to its expected value. Smaller error is better. |
| `precision_at_k`, `recall_at_k` | Of the top retrieved chunks, how many are relevant? Of all known relevant chunks, how many did retrieval find? |
| `ndcg_at_k`, `mrr`, `ir_hit_rate` | Reward placing relevant material early, measure reciprocal rank of the first relevant result, or check for a hit. They distinguish good ordering from mere presence. |
| `memory_recall`, `memory_mrr` | Compare retrieved memories to expected memories for a query: coverage versus the rank of the first match. Matching can use a configurable similarity threshold. |

**Dataset-level evaluation of an evaluator:** `GroundTruthAggregator`
compares a set of predictions with labels. Use precision, recall, F1,
Matthews correlation or Cohen's kappa for decisions/agreement; ROC AUC for
discrimination; Kendall tau, Spearman or Pearson correlation for association;
mean absolute error for numeric error; Brier score and expected calibration
error (`ece`) for probabilistic forecasts/confidence. These are *across-example*
statistics, not additional properties of a single response. Do not treat
normalized rubric grades as calibrated probabilities.

## Embeddings, structural checks and custom rules

| Implementation | Inputs and scoring |
|---|---|
| `Embeddings.cosine_distance`, `manhattan_distance`, `euclidean_distance` | Embed query and document, then compare direction, L1 distance or L2 distance. These are **distances**: smaller is closer; raw values are not necessarily in `[0, 1]`. |
| `SchemaValidator.validate_json`, `validate_json_partial` | Parse output and validate against the configured JSON schema, or check that it is an object containing required keys. Binary pass/fail plus an explanation; no judge needed. |
| Custom Python callable | Supply `Metric(implementation=your_function, selectors=...)`. For instance, compare the requested and actual order IDs for exact equality. Return a numeric grade and optionally diagnostic metadata. |
| `Jury` | Wrap the same judge method across multiple providers or repeated draws. Combine votes/scores and inspect disagreement. This changes how an existing criterion is judged; it is not a new quality dimension. |

## Choosing a useful first set

1. **Start with one outcome and one diagnostic.** For a tool-using assistant,
   try goal accuracy plus tool calling; for a document assistant, start with
   answer relevance plus groundedness. Add a metric when it explains a
   failure the others cannot.
2. **Inspect an individual result before averaging.** Check the selected
   evidence, the rubric, and the judge's reason against a known good and bad
   example. An empty trace, a skipped evaluation and a genuine zero mean
   different things.
3. **Keep comparisons fair.** Use the same tasks, evidence capture, evaluator
   version/model, rubric, and aggregation when comparing agent versions.
   Validate automated grades against human examples before using thresholds.

For more detail: [metric anatomy](component_guides/evaluation/feedback_anatomy.md),
[selector shortcuts](component_guides/evaluation/feedback_selectors/selector_shortcuts.md),
[agent evaluator examples](component_guides/evaluation/agentic_evaluations.md),
[prompt template reference](component_guides/evaluation/feedback_implementations/template_reference.md),
and [custom metrics](component_guides/evaluation/feedback_implementations/custom_feedback_functions.ipynb).
