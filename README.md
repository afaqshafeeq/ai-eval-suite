# 🛡️ Tool-Using Support Agent & LLM Evaluation Suite

A production-style **Agentic AI & Automated QA Evaluation Pipeline** built with **Python, Groq (Llama/GPT-OSS), Pydantic, Pytest, and Streamlit**.

## 🎯 What This Demonstrates
1. **Multi-Turn Agentic Tool Loop (`agent.py`):** Autonomous function calling (`check_order_status`, `get_refund_policy`) with loop-limit safeguards and strict anti-hallucination system guardrails.
2. **Automated LLM-as-a-Judge (`evaluator.py`):** Combines **deterministic assertions** (verifying exact tool calls) with **semantic grading** via a second Judge LLM returning structured Pydantic verdicts.
3. **Pytest CI/CD Regression Suite (`test_agent.py`):** Parameterized test suite covering valid queries, policy boundaries, non-existent order hallucination traps, and prompt-injection attacks.
4. **Live Evaluation Dashboard (`app.py`):** Interactive Streamlit UI to execute the eval suite or chat with the tool-calling agent in real time.

## 🚀 Run Locally & Execute Pytest
```bash
git clone https://github.com
cd ai-eval-suite
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
pytest -v
streamlit run app.py
```
