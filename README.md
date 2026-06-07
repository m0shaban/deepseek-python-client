<div align="center">

# 🌌 DeepSeek Python Client Wrapper

**A robust, developer-friendly Python interface for integrating DeepSeek AI models into your production applications.**

[![Status](https://img.shields.io/badge/Status-Production_Ready-success)](#)
[![Domain](https://img.shields.io/badge/Domain-AI_|_GenAI_Integration-blue)](#)
[![Language](https://img.shields.io/badge/Language-Python_3.8+-3776AB?logo=python&logoColor=white)](#)
[![License](https://img.shields.io/badge/License-MIT-green)](#)

</div>

---

## 📌 Overview
Integrating state-of-the-art Large Language Models (LLMs) like DeepSeek shouldn't be complicated. This library provides a clean, object-oriented Python wrapper around the DeepSeek API, abstracting away the boilerplate HTTP requests, error handling, and streaming logic so you can focus on building intelligent features.

## 🚀 Key Features
- **Seamless Integration:** Drop-in replacement for any project needing an LLM engine upgrade.
- **Robust Streaming Support:** Native handling of server-sent events (SSE) for real-time text generation.
- **Production-Ready Error Handling:** Built-in retries, timeout management, and API rate limit detection.
- **Environment Management:** Automatically loads API keys securely via `.env`.

## ⚙️ Installation

```bash
# Clone the repository
git clone https://github.com/m0shaban/deepseek-python-client.git
cd deepseek-python-client

# Install via pip
pip install -e .
```

## 🧠 Quick Start

1. Create a `.env` file in your root directory and add your DeepSeek API Key:
```env
DEEPSEEK_API_KEY=your_api_key_here
```

2. Initialize the client and generate text:
```python
from deepseek import DeepSeekClient

# Initialize the client (automatically reads from .env)
client = DeepSeekClient()

# Generate a standard response
response = client.generate(
    prompt="Explain quantum computing in simple terms.",
    model="deepseek-chat",
    max_tokens=500
)

print(response.text)
```

### 🌊 Using Streaming

For real-time generation (e.g., in a chatbot interface):

```python
for chunk in client.stream_generate(prompt="Write a poem about the sea"):
    print(chunk, end="", flush=True)
```

## 🏢 Why use this in Enterprise?
As organizations transition towards Industry 4.0 and AI-driven automation, managing vendor lock-in is crucial. This wrapper acts as a middleware abstraction layer. By integrating this library, you can easily swap models, enforce organizational logging, and manage API quotas centrally without rewriting your core application logic.

---

<div align="center">
<i>Developed and Maintained by <a href="https://github.com/m0shaban">Mohamed Shaban</a></i><br>
<i>AI Systems & Digital Transformation Architect</i>
</div>
