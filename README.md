# Cloud Architecture Reviewer — Agentic System

A multi-agent AI system built with **CrewAI + Llama 3.1 8B (local)** that analyzes Terraform HCL or plain-text cloud architecture descriptions and produces structured Markdown review reports covering security vulnerabilities, cost inefficiencies, and best practice recommendations.

> **Zero cost** — runs entirely on Google Colab with a free local LLM. No API keys required.

---

## Features

- Automatically classifies input as Terraform HCL or plain-text description
- Pre-flight **Security Posture Score** (0–100) before agents run — activates STRICT MODE if score < 40
- Three specialized agents working in parallel: Security Reviewer, Cost Optimizer, Report Writer
- DuckDuckGo-powered real-time pricing and advisory lookups with offline fallback
- Automatic report validation — regenerates if any required section is missing
- Outputs structured Markdown reports to `/content/outputs/`

---

## Architecture

```
Input (Terraform HCL / Plain Text)
│
▼
[Controller] — classifies input, sets priority, runs pre-flight score
│
├──► [Security Reviewer] — SecurityPostureScorer + DuckDuckGo
├──► [Cost Optimizer]    — DuckDuckGo pricing search
└──► [Report Writer]     — FileWriterTool → /content/outputs/
```

### Agents

| Agent             | Role                          | Tools                                  |
|-------------------|-------------------------------|----------------------------------------|
| Controller        | Routes and coordinates        | None (delegates)                       |
| Security Reviewer | Finds misconfigurations       | SecurityPostureScorer, DuckDuckGoSearchTool |
| Cost Optimizer    | Identifies cost waste         | DuckDuckGoSearchTool, FileReadTool     |
| Report Writer     | Assembles final report        | FileWriterTool, FileReadTool           |

### Control Loops

| Loop | Trigger | Behavior |
|------|---------|----------|
| Score Threshold Gate | Pre-flight score < 40/100 | Activates STRICT MODE |
| DDG Fallback | DuckDuckGo unreachable | Agents use built-in knowledge |
| Report Validator | Missing required sections | Triggers corrective regeneration |

---

## Stack

| Component       | Technology                                    |
|-----------------|-----------------------------------------------|
| Agent framework | CrewAI                                        |
| LLM             | Llama 3.1 8B Instruct Q4_K_M (llama.cpp)     |
| Embeddings      | sentence-transformers/all-MiniLM-L6-v2        |
| Web search      | DuckDuckGo (ddgs)                             |
| Custom tool     | SecurityPostureScorer (pure Python)           |
| Compute         | Google Colab (T4 or A100 GPU)                 |
| Cost            | $0 — fully free stack                         |

---

## Setup

### Requirements

- Google Colab with GPU runtime (T4 or A100 recommended)
- No external API keys needed

### Install Dependencies

```bash
pip install crewai crewai-tools ddgs chromadb sentence-transformers huggingface_hub litellm
pip install 'llama-cpp-python[server]' --extra-index-url https://abetlen.github.io/llama-cpp-python/whl/cu128
```

### Environment Variables

```python
import os
os.environ["CHROMA_HUGGINGFACE_API_KEY"] = "not-needed"
```

### LLM Configuration

```python
from crewai import LLM

llm = LLM(
    model="hosted_vllm/llama-3.1-8b-instruct",
    base_url="http://localhost:8000/v1",
    api_key="not-needed",
    temperature=0.3,
    max_tokens=4096,
)
```

---

## Running

### Full Crew Review

```python
report, output_path = run_review(
    architecture_input=TEST_CASES["test5_mixed_issues"],
    label="test5_mixed_issues"
)
```

### Custom Architecture

```python
MY_ARCHITECTURE = """
resource "aws_instance" "web" {
  ami           = "ami-0abcdef1234567890"
  instance_type = "t3.micro"
}
"""
my_report, my_path = run_review(MY_ARCHITECTURE, label="custom_review")
```

### Evaluation Metrics Only (no LLM needed)

Run **Step 7** in the notebook — executes `SecurityPostureScorer` on all 5 test cases and produces a pass/fail table with score, critical count, and runtime.

---

## Cell Execution Order

Always re-run cells in this order after any code change:

```
1.  Step 1  — Install dependencies
2.  Step 2  — Download model + start server
3.  Step 3b — Controller logic + shared_state
4.  Step 3  — SecurityPostureScorer tool
5.  Step 4  — Built-in tools (DDG, FileRead, FileWriter)
6.  Step 5  — Agent definitions
7.  Step 6  — Crew builder + run_review()   ← must re-run after ANY fix
8.  Step 7  — Evaluation metrics
9.  Step 8  — Full crew run
10. Step 9  — Display report
```

---

## Output

Reports are saved to `/content/outputs/<label>_<timestamp>.md`

### Required Sections (validated automatically)

- `## Executive Summary`
- `## Security Posture Score`
- `## Critical Issues`
- `## Cost Optimization`
- `## Overall Architecture Score`

### Sample Output

```markdown
# Cloud Architecture Review Report

## Executive Summary
...

## Security Posture Score
Score: 34/100 — STRICT MODE activated

## Critical Issues
- S3 bucket publicly accessible (no ACL restriction)
- EBS volume unencrypted at rest
...

## Cost Optimization
- Downsize m5.4xlarge → m5.xlarge (estimated $180/mo savings)
...

## Overall Architecture Score
42/100
```

---

## Evaluation Results

| Test Case            | Expected Criticals | Expected Score | Status       |
|----------------------|--------------------|----------------|--------------|
| test1_open_s3        | ≥ 2                | 0–60           | PASS         |
| test2_no_encryption  | ≥ 2                | 0–50           | FAIL (fixed) |
| test3_overprovisioned| 0                  | 90–100         | PASS         |
| test4_clean_arch     | 0                  | 85–100         | PASS         |
| test5_mixed_issues   | ≥ 2                | 0–40           | PASS         |

**Current result: 4/5 tests passing** (test2 fix: normalize whitespace before pattern matching)

---

## Known Issues

| # | Symptom | Cause | Fix |
|---|---------|-------|-----|
| 1 | Agent outputs raw JSON instead of executing tools | Llama 3.1 8B doesn't reliably follow ReAct format | Add `max_iter=10, max_retry_limit=5`; strengthen goal wording |
| 2 | `OPENAI_API_KEY is required` on memory save | CrewAI memory defaults to `gpt-4o-mini` | Set `memory=False` in Crew constructor |
| 3 | Step 9 displays raw JSON instead of Markdown | `str(result)` returns tool-call string | Extract `content` field via regex |
| 4 | HCL always classified as plain text | Extra whitespace breaks substring matching | Normalize with `re.sub(r'\s+', ' ', text)` |
| 5 | test2 FAILS evaluation | Pattern matching requires exact spacing | Normalize whitespace in `SecurityPostureScorer._run()` |
| 6 | `UnboundLocalError` on `re.search` | `import re as _re` shadows top-level `re` | Use `re` consistently; ensure `import re` is at top of Step 6 |
| 7 | `duckduckgo_search` renamed warning | Package was renamed | Use `pip install ddgs` and `from ddgs import DDGS` |
| 8 | ChromaDB requires API key | Env var not set | Set `CHROMA_HUGGINGFACE_API_KEY = "not-needed"` |

---

## Project Structure

```
.
├── cloud_arch_reviewer.ipynb      # Main notebook
└── README.md                      # This file
```

---

## License

This project is for academic/research purposes. All components used are open-source and free to use.
