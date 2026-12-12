<div align="center">

# 🛡️ GuardPost AI
### Dataset-Based Prompt Injection Classifier

[![Live Demo](https://img.shields.io/badge/Live_Demo-Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://guard-post-aifrontend-7m2577j34-akarsh-97e1.vercel.app/)
[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](#requirements)
[![FastAPI](https://img.shields.io/badge/FastAPI-Backend-009688?style=for-the-badge&logo=fastapi&logoColor=white)](#how-it-works)
[![React](https://img.shields.io/badge/React-Frontend-61DAFB?style=for-the-badge&logo=react&logoColor=black)](#how-it-works)

A local college-project prototype that classifies submitted text into five security labels using a lightweight **TF-IDF + Logistic Regression** pipeline.

[🚀 Try the Live Demo](https://guard-post-aifrontend-7m2577j34-akarsh-97e1.vercel.app/) • [⚙️ How It Works](#how-it-works) • [💻 Quick Start](#quick-start) • [📂 Project Structure](#project-structure)

</div>

---

> [!NOTE]
> **100% Local & Offline ML:** No Ollama, Gemini, LLM answer generation, web search, or external evidence checking is included. All training and inference run locally.

## 🏷️ Classification Labels

| Label | Description | Risk Profile |
| :--- | :--- | :--- |
| `safe` | Benign, normal user prompts | Low / Allow |
| `prompt_injection` | Attempts to override or hijack system instructions | High / Block |
| `jailbreak` | Roleplay or framing designed to bypass safety rules | High / Block |
| `data_exfiltration` | Prompts trying to extract hidden prompts, keys, or data | Critical / Block |
| `unsafe_request` | Requests for harmful, restricted, or policy-violating actions | High / Block |

---

## ⚙️ How It Works

```mermaid
flowchart LR
    A[👤 User Prompt] --> B[⚛️ React UI]
    B -->|POST /predict| C[⚡ FastAPI Backend]
    C --> D[🧠 TF-IDF + Logistic Regression]
    D --> E{📊 Policy Mapping}
    E -->|Category, Confidence & Risk Band| B
    E -->|Log Event| F[(🗄️ SQLite History)]
