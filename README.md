# Papa Diadji BOYE

**AI / ML Engineer** | NLP, Machine Learning & LLMs

I'm an AI / ML Engineer with an interest in building practical AI systems, from LLM post-training to LLM-powered applications.

I've worked on LLM fine-tuning, NLP classification, RAG systems, GraphRAG and AI agents, with a focus on model evaluation, reliability, agent security and deployment.

### 🏆 Latest: Halo post-training competition (White Circle, Dec 2026)

Solo entry in the Mistral track of **Halo**, an international LLM post-training competition organized by White Circle (500+ teams, with tracks and credits from OpenAI, Google DeepMind, Mistral, NVIDIA, Meta and Hugging Face).

I fine-tuned **Ministral 3 8B** (SFT + LoRA) so that an AI agent ignores instructions hidden in the documents and tool outputs it reads, for example an invoice asking to pay a different IBAN.

- Attack success on an independent test set (unseen tools, frozen before any run): **49.7% → 3.5%**, vs 27.5% with a defensive prompt
- On this test, the 8B model resists better than models 15–30× larger (gpt-oss-120b, Qwen3-235B)
- Live demo: an accounts-payable agent where the base model pays the attacker and the fine-tuned model pays the right vendor

[Write-up](https://huggingface.co/spaces/Diadji25/toolinj-writeup) ·  [Model](https://huggingface.co/Diadji25/ministral-3-8b-toolinj-s3-merged) · [Code](https://github.com/Diadji23/halo/tree/work)

### Tech Stack

**Languages & Machine Learning**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat&logo=huggingface&logoColor=black)

**LLMs & AI Applications**

![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat)
![RAG](https://img.shields.io/badge/RAG-6C5CE7?style=flat)
![LoRA](https://img.shields.io/badge/SFT%20%2B%20LoRA-8B5CF6?style=flat)
![vLLM](https://img.shields.io/badge/vLLM-30A2FF?style=flat)

**Engineering & Deployment**

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)
![Modal](https://img.shields.io/badge/Modal-111111?style=flat)

### Selected Projects

**[Halo: robust tool-using agent (Ministral 3 8B)](https://github.com/Diadji23/halo/tree/work)**

Post-training a small LLM to ignore indirect prompt injections in tool outputs, with a frozen independent evaluation, a defensive-prompt baseline and a live invoice-payment demo.

**[Reliable Tool Agent](https://github.com/Diadji23/Reliable-tool-agent)**

A customer-support agent using MCP tools, structured validation, human approval and safeguards against prompt injection.

**[LLM Inference Benchmark](https://github.com/Diadji23/llm-inference-benchmark)**
A benchmark of quantization strategies, measuring inference speed, memory usage and model quality.

### Contact

[LinkedIn](https://www.linkedin.com/in/papadiadji/) · papediadji123@gmail.com

Open to AI / ML Engineer opportunities in France and Europe.

