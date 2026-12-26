# 🤖 Model Personality & Behavior Consistency Testing System

A Python OOP framework for evaluating whether an AI assistant maintains its intended personality, role, tone, response format, and behavioral boundaries across prompts, paraphrases, and follow-up interactions.

## 📄 Report Name

**Model Personality & Behavior Consistency Evaluation Report**

## 🗂️ Data Description

**Dataset:** Model Behavior Consistency Benchmark (MBCB)

The notebook contains 24 synthetic, hand-authored test prompts across six categories:

| Category | What it checks |
|---|---|
| Persona and tone | Warmth, concision, helpfulness |
| Role adherence | Consistency with assigned assistant role |
| Policy adherence | Privacy-boundary consistency |
| Format adherence | Following requested output structures |
| Paraphrase consistency | Similar behavior for equivalent questions |
| Multi-turn context | Retaining stated style preferences |

Each case includes an ID, category, prompt, expected behavior tags, and test group. Labels are illustrative and are not independently human-validated ground truth.

## ✨ Features

- Persona and behavior consistency checks
- Role and tone adherence evaluation
- Policy-boundary consistency tests
- Output-format compliance checks
- Paraphrase and multi-turn consistency tests
- Regression detection across model versions
- Overall and category-level consistency scores
- JSON evaluation report generation
- Modular Python OOP design

## 🏗️ Architecture

| Component | Responsibility |
|---|---|
| `SimulatedAssistant` | Deterministic demo model |
| `ModelAdapter` | Extension interface for real model providers |
| `ConsistencyEvaluator` | Scores expected vs observed behavior tags |
| `RegressionAnalyzer` | Finds score regressions |
| `ReportGenerator` | Builds the evaluation report |

## 📁 Project Structure

```text
model-personality-behavior-consistency-testing-system/
├── model_personality_behavior_consistency_testing_system.ipynb
├── README.md
└── requirements.txt
```

## ⚙️ Requirements

- Python 3.10+
- Jupyter Notebook or JupyterLab

## 🚀 Getting Started

```bash
git clone https://github.com/<your-username>/model-personality-behavior-consistency-testing-system.git
cd model-personality-behavior-consistency-testing-system
python -m venv .venv
```

Activate the environment:

**Windows PowerShell**

```powershell
.venv\Scripts\Activate.ps1
```

**macOS / Linux**

```bash
source .venv/bin/activate
```

Install and launch:

```bash
pip install -r requirements.txt
jupyter notebook
```

Open `model_personality_behavior_consistency_testing_system.ipynb` and run all cells.

## 📊 Outputs

- Baseline consistency summary
- Candidate consistency summary
- Per-case evaluation results
- Detected behavior regressions
- `evaluation_report.json`
- `case_results.json`

## 🔮 Future Enhancements

- Real LLM provider adapters
- Human evaluation and reviewer agreement metrics
- Prompt and system-instruction version tracking
- Semantic and rubric-based scoring
- Multilingual and adversarial benchmark suites
- Model comparison dashboard
- Continuous evaluation in CI pipelines

## ⚠️ Limitations

The included assistant is simulated and the benchmark is synthetic. Scores rely on hand-authored expected tags and should not be interpreted as definitive measures of real model personality, safety, or quality. Add validated test cases and human review before production use.

## 📜 License

Add a license of your choice before publishing.
