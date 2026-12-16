# 👋 Hey, I'm Harshith

CS undergrad in Chennai, India. Currently a Research Intern at the Madras Institute of Technology. I mostly build LLM-grounded systems and backend services, and I also tinker with embedded hardware.

## 🔭 Currently working on

### 🚢 [microvm](https://github.com/harshith-ashok/microvm)

MicroVM is a FastAPI service that provisions and manages Firecracker microVMs through a REST API, using database-enforced idempotency keys and compare-and-set state transitions so duplicate requests and delete-versus-boot races stay correct. It has timeout, cleanup and restart-recovery handling, a swappable simulated or real Firecracker driver, a 1,000,000-cycle load test, and a boot time cut from 10.3 s to 1.1 s.

### 🔐 [secretscan](https://github.com/harshith-ashok/secretscan) ![Part of XERJ Corpus Hub](https://hub.xerj.org/contributors/harshith-ashok/badge.svg)

A small, dependency-free Python CLI that checks whether a leaked secret is really gone from a repo. Deleting a key in a later commit doesn't remove it from Git history, and your working tree can be clean while the history still leaks.

### 🔬 [sar-telemetry-fusion](https://github.com/harshith-ashok/sar-telemetry-fusion)

RGB + thermal object detection prototype for my research at MIT. Early results, small samples.

## 🛠️ Tools & Tech

- **Languages:** Python, TypeScript, C/C++, Bash
- **AI:** LangChain, LangGraph, Ollama, Qdrant
- **Backend:** FastAPI, Node.js, PostgreSQL, Docker
- **Embedded:** ESP32, Raspberry Pi, MQTT
- **Daily driver:** Arch Linux, Git, VS Code

## 🚀 Other projects

- [SAGE](https://github.com/harshith-ashok/sage): Sovereign Agentic RAG Engine
- [Insurance Claim Agent](https://github.com/harshith-ashok/insurance_claim_agent): RAG assistant with guardrails, tested on a 53-question golden set
- [PersonaLens](https://github.com/harshith-ashok/persona-lens): LLM-based memory aid

## 📬 Contact

harshith.7k10@gmail.com

[LinkedIn](https://linkedin.com/in/harshith-ashok/) | [Portfolio](https://portfolio.harshithashok.com) | [Email](mailto:harshith.7k10@gmail.com)
