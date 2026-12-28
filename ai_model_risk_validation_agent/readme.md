# AI Model Risk Validation Agent

A custom LLM-powered agent for credit risk model validation, statistical analysis, and supervisory research. The system translates natural-language validation requests into executable plans, invokes deterministic Python tools, retrieves relevant supervisory guidance, and produces an auditable validation report through an interactive Gradio application.

The project combines **agentic AI, credit risk analytics, quantitative model validation, and AI governance**. It is implemented in Python and designed to run in Google Colab using an open-weight LLM, without an external agent orchestration framework.

> **Research prototype:** All borrower portfolios are synthetic. The application supports independent human review; it does not approve models, establish regulatory compliance, or demonstrate production readiness.

## Project Objectives

- Develop an AI agent capable of interpreting model validation requests and coordinating analytical tools.
- Evaluate the discrimination, calibration, uncertainty, and population stability of a probability of default (PD) model.
- Integrate retrieval-augmented generation (RAG) for supervisory research with identifiable source citations.
- Separate LLM reasoning and planning from deterministic statistical calculations.
- Evaluate the agent itself through structured behavioral benchmarks and unseen validation requests.
- Provide an interactive interface, execution audit trail, and downloadable validation report.

## System Architecture

The selected architecture is a **plan-and-execute agent (V3)**. The LLM determines the requested analytical workflow, while Python validates the plan, enforces execution constraints, computes metrics, and assembles the quantitative evidence.

```mermaid
flowchart TD
    A[User validation request] --> B[Data quality preflight]
    B --> C{Valid input?}
    C -->|No| D[Block execution]
    C -->|Yes| E[Resolve available tools]
    E --> F[LLM execution planner]
    F --> G[Deterministic plan validation]
    G --> H[Conditional tool execution]
    H --> I[Statistical validation tools]
    H --> J[Regulatory RAG research]
    I --> K[Structured evidence and audit trail]
    J --> K
    K --> L[Comprehensive evidence check]
    L --> M[Dashboard and downloadable report]
    M --> N[Independent human review]
```

### Agent Controls

- Mandatory data quality checks before analytical execution.
- Tool availability determined by the arguments present in the execution context.
- Structured execution plans validated for permitted tools, supported conditions, dependencies, and duplicate steps.
- Deterministic evaluation of conditional actions, such as performing additional calibration analysis only when the model underpredicts defaults.
- Separation of calculated numerical evidence from LLM-generated supervisory research.
- Citation-identifier validation and traceable regulatory source references.
- A comprehensive report is generated only when all seven tools have executed successfully, preflight passes, no unresolved requests are reported, and the citation check passes.

Completion of an execution plan does not by itself establish that all user requirements have been satisfied. The comprehensive evidence check addresses this for the full-validation demonstration; targeted requests retain their own execution scope.

## Analytical Tool Registry

| Tool | Purpose | Key outputs |
|---|---|---|
| `evaluate_data_quality` | Validate inputs before execution | Sample size, missing values, valid binary outcomes, valid probabilities |
| `evaluate_discrimination` | Assess borrower ranking | ROC-AUC, Gini coefficient, KS statistic |
| `evaluate_calibration` | Assess predicted default probabilities | Brier score, observed default rate, mean PD |
| `evaluate_calibration_curve` | Evaluate calibration across risk groups | Calibration curve, group-level gaps, weighted absolute calibration gap |
| `evaluate_uncertainty` | Quantify sampling uncertainty | Percentile bootstrap confidence intervals for AUC, Brier score, and PD gap |
| `evaluate_stability` | Detect distributional changes against a reference portfolio | Population Stability Index (PSI), Characteristic Stability Index (CSI) |
| `research_guidance` | Retrieve and summarize relevant supervisory material | Research response, source identifiers, citations, citation-check status |

## Credit Risk Model and Experimental Design

A logistic regression PD model is fitted on a synthetic development portfolio using standardized borrower characteristics. The fitted model is then applied to a separate validation portfolio and a stressed portfolio without refitting.

| Portfolio | Observations | Purpose |
|---|---:|---|
| Development / reference | 6,000 | Model fitting and stability reference |
| Validation | 3,000 | Independent synthetic sample from the baseline population |
| Stressed | 3,000 | Simulated shifts in borrower risk characteristics and default propensity |

The model uses credit score, debt-to-income ratio, utilization, and prior delinquencies. The stressed portfolio is a controlled synthetic scenario, not an institution-specific or regulatory stress-testing exercise.

### Experiment 1 — Credit Risk Model Validation

| Metric | Validation portfolio | Stressed portfolio |
|---|---:|---:|
| ROC-AUC | 0.7864 | 0.7933 |
| Gini coefficient | 0.5728 | 0.5866 |
| KS statistic | 0.4526 | 0.4346 |
| Brier score | 0.0639 | 0.1556 |
| Observed default rate | 7.90% | 25.50% |
| Average predicted PD | 8.70% | 17.18% |
| Predicted minus observed PD (percentage points) | +0.80 | -8.32 |
| Score PSI | 0.0058 | 0.4836 |

**Key finding:** Ranking performance remains broadly comparable under the simulated stress, while the model materially underpredicts the aggregate default rate in the stressed sample. All ten evaluated risk groups exhibit underprediction.

The Brier score increases under stress, but because default prevalence also changes substantially, the raw Brier scores alone should not be interpreted as a pure measure of calibration deterioration. The direction and magnitude of probability bias are additionally assessed using the PD gap, calibration curve, and bootstrap intervals.

#### Statistical Uncertainty

Reported 95% percentile bootstrap intervals use 1,000 paired borrower-level resamples under the assumption of independent observations and a fixed fitted model.

| Portfolio | Metric | Estimate | 95% confidence interval |
|---|---|---:|---|
| Validation | ROC-AUC | 0.7864 | [0.7570, 0.8163] |
| Validation | Brier score | 0.0639 | [0.0569, 0.0708] |
| Validation | PD gap (pp) | +0.7981 | [-0.1073, 1.6776] |
| Stressed | ROC-AUC | 0.7933 | [0.7742, 0.8121] |
| Stressed | Brier score | 0.1556 | [0.1461, 0.1649] |
| Stressed | PD gap (pp) | -8.3201 | [-9.6891, -6.9739] |

The stressed portfolio's PD gap interval excludes zero, supporting evidence of aggregate underprediction within the assumed simulation and bootstrap framework. The validation portfolio's PD gap interval includes zero.

#### Population and Characteristic Stability

| Stability measure | Validation | Stressed |
|---|---:|---:|
| Score PSI | 0.0058 | 0.4836 |
| CSI — Credit score | 0.0069 | 0.5227 |
| CSI — Debt-to-income | 0.0035 | 0.3388 |
| CSI — Utilization | 0.0065 | 0.4036 |
| CSI — Prior delinquencies | 0.0064 | 0.0375 |

The largest measured characteristic shift in the stressed sample is credit score. Stability indices detect distributional changes; they do not establish causation. The dashboard uses illustrative monitoring thresholds of 0.10 and 0.25 rather than mandatory regulatory or institution-specific acceptance criteria.

<!-- Optional: after uploading the exported figures, uncomment these images and verify their paths.
![Stressed portfolio calibration curve](figures/calibration_curve.png)
![Population and characteristic stability](figures/population_stability.png)
-->

## Regulatory Retrieval-Augmented Generation

The RAG component retrieves relevant page-level document chunks using TF-IDF similarity, provides the retrieved passages to the LLM, and returns a research response with source identifiers and page references. The demonstration corpus includes the Federal Reserve's [SR 26-2 supervisory guidance document](https://www.federalreserve.gov/supervisionreg/srletters/SR2602a1.pdf).

The research component supports discussion of outcomes analysis, ongoing monitoring, performance deterioration, and possible recalibration or redevelopment of the underlying credit risk model. Citation checks verify identifiers against retrieved sources; they do not establish that each claim is semantically supported or that the guidance applies to the AI agent itself. Regulatory interpretation remains subject to independent human review.

## Experiment 2 — Evaluating the Agent

Three agent architectures were compared on a development benchmark of 10 behavioral test cases. Tests include scoped tool requests, conditional follow-ups, unavailable tools, invalid input data, and regulatory research. An additional seven unseen prompt scenarios were used to compare V1 and V3.

| Architecture | Description | Development strict pass rate | Development expected behavior rate | Holdout strict pass rate |
|---|---|---:|---:|---:|
| V1 | Iterative LLM tool selection | 70% | 100% | 42.86% |
| V2 | Iterative selection with optimized prompting | 60% | 70% | Not evaluated |
| V3 | Validated plan-and-execute workflow | 80% | 90% | 100% |

### Holdout Benchmark Results

| Evaluation metric | Agent V1 | Agent V3 |
|---|---:|---:|
| Tests passed (strict) | 3 / 7 | 7 / 7 |
| Strict pass rate | 42.86% | 100% |
| Expected behavior rate | 85.71% | 100% |
| Average tool precision | 70.83% | 100% |
| Average tool recall | 100% | 100% |
| Average runtime | 5.2256 s | 4.6997 s |

Expected behavior considers required tool execution and applicable status, preflight, ordering, availability, and citation checks. Strict passes additionally require no unexpected tools. Average tool precision and recall are calculated over analytical test cases with required tools, excluding the mandatory preflight from tool-selection scoring.

**Architecture selection:** V3 achieved a 57.14 percentage-point improvement in strict pass rate on the seven-case holdout while preserving tool recall in that evaluation. V3 was therefore selected for the dashboard. It did not pass every development test, and the small benchmark uses synthetic portfolios; these results demonstrate promise within the experimental scope rather than general agent reliability. Runtime measurements are specific to the recorded Colab environment.

<!-- Optional: after uploading, uncomment the benchmark figure.
![Agent architecture benchmark comparison](figures/agent_benchmark_comparison.png)
-->

## Interactive Application

The Gradio interface provides access to both baseline and stressed synthetic portfolios. Users enter natural-language validation instructions and an optional regulatory research question. Results are presented in the following tabs:

- **Overview:** Data quality, discrimination, and calibration metrics.
- **Calibration:** Observed default rates versus predicted probabilities across risk groups.
- **Uncertainty:** Bootstrap estimates and confidence intervals.
- **Stability:** PSI and CSI tables and charts.
- **Regulatory Research:** Retrieved and cited supervisory research.
- **Validation Report:** Integrated findings and a downloadable Markdown report when comprehensive evidence is available.
- **Execution Plan:** The validated plan used for the current run.
- **Audit Trail:** Complete structured execution state, including available tools and unresolved requests.

Example request:

> Perform a comprehensive model validation covering discrimination, calibration, calibration curve, statistical uncertainty, population and characteristic stability, and relevant supervisory guidance on outcomes analysis and ongoing model monitoring.

Conditional request:

> Evaluate calibration. If the model underpredicts defaults, perform a calibration curve analysis.

<!-- Optional: after uploading, uncomment the dashboard screenshot.
![Gradio model validation dashboard](figures/dashboard.png)
-->

## Technology Stack

| Component | Technology |
|---|---|
| Language model | Qwen3-4B-Instruct-2507, open-weight LLM |
| LLM inference | Hugging Face Transformers and PyTorch |
| Agent orchestration | Custom Python tool registry, planner, plan validation, and execution engine |
| Financial and statistical analytics | NumPy, Pandas, scikit-learn |
| Regulatory retrieval | TF-IDF similarity and page-based document chunks |
| Visualization | Matplotlib |
| User interface | Gradio |
| Development environment | Google Colab |

## Repository Organization

The notebook is the primary entry point for the project. The following layout is intended for the exported project assets; figure and result files can be generated from the notebook.

```text
ai_model_risk_validation_agent/
├── README.md
├── ai_model_risk_validation_agent.ipynb
├── figures/
│   ├── calibration_curve.png
│   ├── population_stability.png
│   ├── agent_benchmark_comparison.png
│   └── dashboard.png
└── results/
    ├── development_benchmark.csv
    ├── holdout_benchmark.csv
    ├── quantitative_findings.csv
    ├── bootstrap_confidence_intervals.csv
    ├── stability_results.csv
    ├── execution_audit.json
    └── model_validation_report.md
```

## Getting Started

1. Open `ai_model_risk_validation_agent.ipynb` in Google Colab.
2. Select a GPU runtime (Runtime → Change runtime type → GPU). GPU availability and memory depend on the Colab session.
3. Run the notebook's installation and initialization cells to load dependencies, the LLM, and the supervisory document.
4. Run the synthetic data generation, model fitting, statistical tools, RAG, and agent definition cells in order.
5. Execute the benchmark cells to reproduce the architecture comparisons.
6. Run the final Gradio launch cell. Open the temporary share link using the credentials generated in the notebook.
7. Select the stressed or validation portfolio, enter a validation request, and review the dashboard and audit trail. A full completed run also makes the Markdown report available for download.

No proprietary borrower records are needed. The demo link is temporary and should not be used for confidential information. Do not publish generated passwords, credentials, or active share links. Exact dependency versions should be recorded from the working Colab runtime before releasing a pinned requirements file.

## Limitations and Future Work

- **Synthetic data:** The findings do not establish model validity on real borrower populations or macroeconomic stress scenarios.
- **Validation scope:** The tools address selected quantitative performance, stability, and monitoring activities; they do not cover all aspects of model validation, such as full conceptual soundness review, implementation verification, or institution-specific governance.
- **Uncertainty:** Bootstrap intervals assume independent observations and a fixed model; they do not capture all model-development uncertainty or dependence among borrowers.
- **Agent reliability:** Small development and holdout benchmarks cannot establish generalization or production readiness. An LLM may omit a required action or produce an unsuitable plan. Broader adversarial and independent evaluation is needed.
- **RAG grounding:** The retrieval corpus is limited. Citation-identifier checks are not semantic entailment checks or regulatory compliance assessments.
- **Human oversight:** The dashboard shows the executed plan and supports review of evidence. It does not enforce a separate pre-execution human approval step or automatically approve the credit risk model.
- **Potential extensions:** Representative real-world data (with appropriate permissions), time-based validation, challenger models, more robust retrieval and claim verification, expanded agent evaluation, configurable monitoring policies, and a separate plan-approval workflow.

---

**Project takeaway:** A financial AI agent should not be trusted merely because it produces a plausible answer. This project demonstrates an approach that combines LLM-based orchestration with deterministic statistical evidence, explicit controls, traceable research, and empirical evaluation of the agent itself.
