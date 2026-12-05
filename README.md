# MD Zahid Hasan

AI engineer in Barcelona. I build multi-agent and LLM systems, and I measure them: what each step
costs, where the time goes, and whether the extra agents earn their place.

## Projects

**[regwatch](https://github.com/zahidhasancode/regwatch)** — multi-agent system that reads EU and
Spanish regulation every day, decides what matters for a given company, and drafts a cited brief that a
person approves before anything is sent. A LangGraph router fans out to four domain specialists in
parallel, an aggregator reconciles them and a critic checks the draft; an MCP server exposes the corpus;
the crawlers run on AWS (Lambda, S3, SQS, Terraform). It is built to answer one question — did four
agents beat one? — so tokens, cost and latency are recorded per step and an eval harness with a CI gate
compares the variants. Accuracy is not measured yet: the golden set is still being labelled by hand.

**[llm-engine](https://github.com/zahidhasancode/llm-engine)** — LLM serving engine built from scratch in
PyTorch: own Qwen2 model, KV cache, continuous batching and an OpenAI-compatible streaming API. 229 tokens/s
on one Tesla T4, against 32 for Hugging Face `generate` and 1,680 for vLLM. The gap was traced by removing
one thing at a time: HTTP costs only 3–5 %, and vLLM's attention kernel is what keeps large batches cheap.

**[iot-botnet-detection-federated-learning](https://github.com/zahidhasancode/iot-botnet-detection-federated-learning)** —
federated botnet detection on the real N-BaIoT dataset, one client per device, with 9 clients run as
Docker containers on AWS. Attacked three ways and defended with median, trimmed mean and Krum: a backdoor
worked 98.4 % of the time while F1 stayed at 0.999, and only Krum stopped it.

**[text2sql-qlora](https://github.com/zahidhasancode/text2sql-qlora)** — completed QLoRA fine-tune of
Qwen2.5-1.5B: execution accuracy on 500 held-out questions rose from 61.6 % to 71.8 %.

**[voxera](https://github.com/zahidhasancode/voxera)** — real-time voice agent prototype. Streaming
speech-to-text → LLM → text-to-speech over one WebSocket, with turn-taking, barge-in during playback,
sentence-by-sentence speech and a benchmark that measures latency from outside; barge-in 63 ms median with
Deepgram. Python, FastAPI.

**[llm-data-platform](https://github.com/zahidhasancode/llm-data-platform)** — prototype pipeline for
dataset versioning and config-driven runs (training and evaluation steps are simulated stubs).

**[llm-evaluation-platform](https://github.com/zahidhasancode/llm-evaluation-platform)** — prototype
service for storing LLM request data, running evaluators and aggregating quality, latency and cost.

**Fine-tuning study notebooks** (QLoRA setups) — [Mixtral 8x7B](https://github.com/zahidhasancode/Finetuning-mixtral8x7b),
[LLaMA 2 7B](https://github.com/zahidhasancode/Fine-Tuning-Llama-Custom-dataset).

**Retrieval** — [RAG backend with FastAPI and FAISS](https://github.com/zahidhasancode/RAG-APPLICATION),
[RAG chatbot](https://github.com/zahidhasancode/RAG-Chatbot-Application).

**Earlier work** — [worker detection with YOLOv8](https://github.com/zahidhasancode/garment-worker-detection-yolov8).

## Working with

Python · PyTorch · Hugging Face · FastAPI · LangGraph · LangChain · MCP · vLLM ·
Docker · Kubernetes · Terraform · AWS

## Background

- Co-founder and AI engineer at Scaling Protos (ESADE eWorks, Barcelona)
- Earlier: Devolved AI (machine learning engineer) and Secure Intelligent (Hura, privacy-preserving AI;
  [listed by the Paris Peace Forum](https://parispeaceforum.org/projects/hura-decentralized-train-llm/)
  for the AI Action Summit, Paris 2025)
- Spanish work permit; English and Spanish

## Contact

[LinkedIn](https://www.linkedin.com/in/md-zahid-hasan-88321716a) · zahidhasancode.ml@gmail.com
