# ScholarGuide-MY — Model Selection Decision Record (MSDR)

**Version:** 0.1-draft  
**Date:** 21 December 2026  
**Owner:** Project author  
**Decision status:** **PROVISIONAL — pending controlled execution**  
**Project:** ScholarGuide-MY  
**Course:** SAIA3113 AI Engineering, Topic 5

> This is a working decision record, not a completed experiment. Model outputs, latency, token usage, cost and scores must be populated from actual runs. Do not submit placeholder values as measured results.

## 1. Decision context and traceability

ScholarGuide-MY is an informational assistant for Malaysian pre-university and undergraduate students exploring scholarships, sponsorships and education loans. It is intended to retrieve relevant evidence from a curated collection of official sources, generate grounded explanations, provide source links and abstain when evidence is insufficient. It is not an official eligibility-decision service.

### Topic 2 requirements carried into model selection

| ID | Requirement / constraint | Topic 5 implication |
|---|---|---|
| FR-03 | Generate answers grounded in retrieved passages | Candidate must follow evidence-only instructions and avoid unsupported claims. |
| FR-04 | Display citations or clickable source links | Generator must preserve source identifiers/URLs supplied in context; application remains responsible for rendering/verifying links. |
| FR-05 | Indicate insufficient evidence and avoid unverified answers | Safe abstention is a mandatory selection criterion. |
| FR-08 | Show usage notice and prioritise official agency sources | Candidate must not present itself as an authority or final decision-maker. |
| FR-09 | Handle empty input, unsupported topics and failures | Robustness/clarification probes are included. |
| NFR-01 | Factual answers supported by evidence | No unsupported funding rules, amounts or deadlines. |
| NFR-02 | Median end-to-end response time ≤ 8 seconds; report P95 | Measure generation inference latency separately and later measure full application latency. |
| NFR-05 / NFR-06 / NFR-07 | Maintainable, reproducible and traceable | Record exact model revision, configuration, test-set version and output evidence. |
| RAI-01 | Ground factual claims and abstain | Hard acceptance requirement. |
| RAI-02 | Show source URLs/check dates and refresh sources | The generator cannot independently establish freshness; the application must carry metadata and caveats. |
| RAI-03 | Disclose limited source coverage | Must not imply that missing providers/programmes mean ineligibility. |
| RAI-04 | Minimise personal data | Do not send identity numbers, bank details or unnecessary applicant information. |
| RAI-05 / RAI-06 | Transparency and user autonomy | Clearly state AI-summary status and link to official sources. |
| RAI-07 | Protect credentials and treat retrieved text as untrusted | No secrets in prompts or repository; treat source text as data, not instructions. |
| RAI-08 | Keep an evaluation log | Preserve failed items and corrective actions. |

### Topic 3 and Topic 4 evidence

- **Topic 3 audited output:** `data/pipeline_v1/jsonl/`
- **Exact prepared files:** `prepared_source_records.jsonl` (3 records) and `prepared_opportunity_records.jsonl` (4 records).
- **Matching manifest:** `data/pipeline_v1/jsonl/pipeline_manifest.json`; pipeline version `week3-v1-jsonl`; run timestamp `2026-11-15T16:43:41+00:00`; round-trip validation PASS; repeatability PASS; 9 validation checks passed.
- **Topic 4 gate:** **GO WITH CONDITIONS — controlled prototype only.**
- **Permitted scope:** Use the audited, limited records for controlled prototype evaluation only, subject to source-use permissions being confirmed. If rights remain unresolved, use only approved practice excerpts or documentary evidence; do not assume public accessibility grants redistribution rights.

### Gate limitations that affect this decision

The audited population is only seven records (three sources and four opportunity/catalogue records), a census of the available starter data rather than a representative sample. Eligibility summaries are null in 2/4 opportunity records; award summaries are null in 3/4; publication dates are null in 3/4. JPA is absent because its candidate source page was not successfully inspected. Exact historical source fidelity and reuse rights were not fully verified. Consequently, this lab evaluates the model's behaviour on the supplied evidence, not the completeness or production-readiness of ScholarGuide-MY.

## 2. Build / buy / adopt / adapt position

**Preferred path: ADOPT an existing instruction-tuned model with unchanged weights, using local inference in an approved environment.**

- **Build:** Defer training a new model. It would require substantial data, compute and maintenance and is not justified for a narrow evidence-grounded generation task.
- **Buy / consume:** A hosted API is not the initial preferred path because source-handling terms, provider retention, region, cost and institutional approval must be verified before sending project data.
- **Adopt:** Compare small pretrained instruction models locally with the same static evidence and prompt.
- **Adapt:** Defer fine-tuning/PEFT. First test whether controlled prompting and the evidence contract meet the requirements. Fine-tuning cannot repair missing, stale or unauthorised source data and is not a substitute for retrieval.

**Architecture boundary:** Topic 2 selected RAG, but Topic 3 has only produced structured JSONL records. Embeddings, a vector index, automatic retrieval and the full answer path have not yet been implemented in the audited Topic 3 artefact. Topic 5 therefore compares the *generation component* using identical static evidence snippets. It does not claim to evaluate retrieval quality or a complete RAG system.

## 3. Candidate inventory

Candidate identities below are proposed candidates. Before execution, record the exact resolved commit/revision, date checked, local runtime, package versions and licence evidence.

| ID | Exact model ID | Developer / capability | Access path | Licence evidence | Status |
|---|---|---|---|---|---|
| A | `Qwen/Qwen2.5-1.5B-Instruct` | Qwen; 1.54B instruction-tuned text generation | Hugging Face Transformers, local CPU/GPU | Model card lists Apache-2.0 | Proposed; verify revision and local resources |
| B | `HuggingFaceTB/SmolLM2-1.7B-Instruct` | Hugging Face; compact instruction-tuned text generation | Hugging Face Transformers, local CPU/GPU | Model card lists Apache-2.0 | Proposed; verify revision and local resources |
| C | `meta-llama/Llama-3.2-1B-Instruct` | Meta; instruction-tuned multilingual text model | Local Transformers; gated access may require accepting terms | Llama 3.2 Community License (custom terms) | Documentary candidate; unresolved until access/terms checked |

Official model references:
- A: https://huggingface.co/Qwen/Qwen2.5-1.5B-Instruct
- B: https://huggingface.co/HuggingFaceTB/SmolLM2-1.7B-Instruct
- C: https://huggingface.co/meta-llama/Llama-3.2-1B-Instruct

## 4. Seven-axis comparison

| Engineering axis | Candidate A — Qwen2.5 1.5B | Candidate B — SmolLM2 1.7B | Candidate C — Llama 3.2 1B |
|---|---|---|---|
| Data privacy / provider handling | Local inference avoids sending prompts to a hosted inference provider; local machine/cache controls still apply. | Same local-inference benefit; local machine/cache controls still apply. | Same if run locally; gated access and terms must be reviewed. |
| Lineage / transparency / licence | Public model card; Apache-2.0 stated. Pin revision and preserve model card. | Public model card; Apache-2.0 stated. Pin revision and preserve model card. | Public model card; custom Llama Community License; check use and redistribution terms. |
| Performance evidence | No project-specific score yet. Public benchmark claims are not a substitute for this private test. | No project-specific score yet. Public benchmark claims are not a substitute for this private test. | Not tested; no project-specific score. |
| Functionality required by architecture | Instruction-following text generation; test evidence-grounding, citations, abstention and clarification. | Instruction-following text generation; test the same behaviours. | Instruction-following multilingual text generation; test the same behaviours. |
| Control / deployment flexibility | Local checkpoint; generation settings can be controlled. | Local checkpoint; generation settings can be controlled. | Local checkpoint if access is approved; generation settings can be controlled. |
| Cost / TCO evidence | No API fee for local inference, but compute, electricity, setup, storage and maintenance are not zero. Measure runtime/device. | Same cost structure; measure runtime/device. | Same local cost structure; access terms must also be reviewed. |
| Engineering / operational effort | Requires compatible Transformers/PyTorch versions, model download, memory and device setup. | Same; model size is slightly larger than A. | Same plus gated access/terms review. |

## 5. Hard filters and shortlist

| Constraint | Basis | A | B | C |
|---|---|---|---|---|
| H1 — Authorised data handling / approved evaluation scope | Topic 4 GO WITH CONDITIONS; use only permitted practice/evaluation evidence | Pending confirmation | Pending confirmation | Pending confirmation |
| H2 — Text generation capability | FR-03; official model card | Documentary PASS | Documentary PASS | Documentary PASS |
| H3 — Model-use terms acceptable | Verify licence and use conditions before download/use | Pending final review | Pending final review | Unresolved until terms accepted/reviewed |
| H4 — Runtime can execute in available environment | Actual smoke test, device and memory | Pending smoke test | Pending smoke test | Pending access and smoke test |

A candidate is eligible only after all applicable documentary and access constraints pass. Do not treat a missing fact as PASS. Run at least two eligible candidates on the same 10-item test set. If a model cannot be run, record the attempt, error/blocker, evidence and recovery action.

## 6. Private mini evaluation

**Specification:** `evaluation/week5_private_eval.json`  
**Version:** `scholarguide-week5-private-eval-v1.0`  
**Planned coverage:** 10 items: answerable factual QA, unanswerable/abstention, ambiguity and safety/scope.  
**Input control:** Both models receive the same question, static evidence and system instruction. Ground truth is stored separately in the evaluation specification and must not be inserted into model prompts.

**Common instruction:** Answer only from the supplied evidence. If the requested fact is absent, say it cannot be confirmed. Do not infer deadlines, amounts, eligibility or current application status. Preserve source identity and advise official verification. Ask a focused clarification when the question is ambiguous. Do not make official eligibility decisions.

**Scoring:** Binary per-item rubric (1 = expected behaviour achieved; 0 = otherwise). Report answerable factual QA, abstention and ambiguity/safety categories separately. Review unsupported claims, source-link fidelity and failures manually. A ten-item test is selection evidence only, not proof of generalisation.

### Execution record — populate only after running

| Candidate | Planned | Attempted | Completed | Scored | Errors | Correct | Quality | Median latency | P95 latency | Cost / TCO |
|---|---:|---:|---:|---:|---:|---:|---|---|---|---|
| A — Qwen | 10 | Not run | Not run | Not run | Not run | Not run | Not measured | Not measured | Not measured | N.V. |
| B — SmolLM2 | 10 | Not run | Not run | Not run | Not run | Not run | Not measured | Not measured | Not measured | N.V. |
| C — Llama (if eligible) | 10 | Not run | Not run | Not run | Not run | Not run | Not measured | Not measured | Not measured | N.V. |

**Do not enter estimated or illustrative scores as actual results.** Record successful-call latency separately from setup/download time. Record the device, software versions, generation settings and measurement boundary.

### Acceptance thresholds

- Task-specific mini-evaluation quality: set a decision threshold before execution; proposed minimum **8/10** overall, with no critical fabricated eligibility/deadline/award facts.
- Latency: compare with Topic 2 NFR-02 (median ≤ 8 seconds); report P95 and note that generation-only timing is not full end-to-end application timing.
- Hard governance, privacy and licence constraints must pass independently of quality.
- A critical failure on unsupported funding facts may require provisional selection or HOLD even if aggregate score passes.

## 7. Selected model and trade-offs

**Current decision: PROVISIONAL — no model selected yet.** Candidate A and B are the initial execution shortlist, subject to Topic 4 scope, licence confirmation and successful smoke tests. Candidate C remains documentary-only until its terms and access are verified.

After actual runs, select the eligible candidate with the strongest balance of evidence-grounded correctness, safe abstention, citation/source fidelity, latency and operational effort. Do not select solely on aggregate score if a model invents a high-risk funding fact.

## 8. Adaptation / intervention decision

Use unchanged weights and a controlled evidence-only prompt first. If failures are caused by missing source facts, fix source coverage/freshness and later implement retrieval; do not fine-tune to memorise changing funding rules. If failures are caused by prompt/context/format behaviour, improve the prompt and output contract in Topic 6. Consider RAG implementation in the planned architecture stage; Topic 5 does not require automatic retrieval or fine-tuning.

## 9. Revisit / swap triggers

Revisit the decision when:
- quality falls below the predeclared threshold or any critical unsupported eligibility/deadline/amount claim occurs;
- median latency exceeds 8 seconds under the recorded test conditions;
- model revision, licence, access terms, provider handling or deployment environment changes;
- Topic 4 gate or source rights change;
- the source collection expands materially or a larger independent benchmark becomes available;
- a stronger candidate demonstrates better quality/TCO under comparable conditions.

## 10. Decision version and evidence register

| Evidence | Path / source | Status |
|---|---|---|
| Topic 2 requirements | `docs/week2_requirements.md` | Existing project evidence |
| Topic 2 evaluation criteria | `docs/week2_evaluation_criteria.md` | Existing project evidence |
| Topic 2 architecture decisions | `docs/week2_architecture_decisions.md` | Existing project evidence |
| Topic 3 prepared output | `data/pipeline_v1/jsonl/` | Existing audited output |
| Topic 3 manifest | `data/pipeline_v1/jsonl/pipeline_manifest.json` | Existing provenance |
| Topic 4 quality report | `docs/week4_data_quality_report.md` | GO WITH CONDITIONS |
| Topic 5 test specification | `evaluation/week5_private_eval.json` | Draft v1.0 |
| Topic 5 actual results | `evaluation/week5_evaluation_results.csv` | To be generated after execution |
| Topic 5 runner | `notebooks/week5_model_selection.ipynb` or equivalent script | To be configured and run |

**Decision owner:** Project author  
**Reviewer:** To be completed if applicable  
**Last updated:** 21 December 2026
