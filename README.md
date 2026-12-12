# Angel LLM Family

**Angel** is an open-source, lightweight, and quantized Large Language Model (LLM) family developed by **[emirhan.0312](https://github.com)** under the **Project-0312** ecosystem.

Designed for coding assistance, Linux/system engineering tasks, and everyday conversation in both **Turkish** and **English**, Angel models are fine-tuned using **Unsloth** and **LoRA** to run efficiently on consumer hardware and low-VRAM GPUs.

---

## Models

| Model | Parameters | Base Architecture | Quantization | Size | Hugging Face |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Angel-3b** | 3.1B | `Qwen2.5-Coder-3B-Instruct` | `Q4_K_M` (GGUF) | ~1.93 GB | [emirhan0312/Angel-3b-GGUF](https://huggingface.co) |
| **Angel-27b** | 27B | `Bonsai-27B-unpacked` | LoRA / 1-bit Ready | ~150 MB (LoRA) | [emirhan0312/Angel-27b-LoRA](https://huggingface.co) |

---

## Key Features

* **Low-VRAM Optimized:** Runs smoothly on entry-level GPUs (such as 4 GB VRAM cards) as well as modern CPUs.
* **Bilingual Support:** Native understanding and generation in **Turkish (`tr`)** and **English (`en`)**.
* **Code & System Focused:** Fine-tuned for Python, C++, Bash, web development, and Linux troubleshooting.
* **Offline & Private:** 100% local execution with zero telemetry or cloud dependencies via `llama.cpp` or `Ollama`.

---

## Quick Start

### 1. Run with `llama.cpp`

Download `Angel-3b.gguf` from Hugging Face and start a local OpenAI-compatible server:

```bash
llama-server -m Angel-3b.gguf -ngl 99 --port 8080
```

Or chat directly via CLI:

```bash
llama-cli -m Angel-3b.gguf -ngl 99 -sys "Sen Angel-3b. emirhan.0312 tarafından, Project-0312 çatısı altında geliştirilmiş Türkçe konuşan, yardımsever ve uzman bir yapay zeka ve kodlama asistanısın."
```

### 2. Run with Ollama

Create a `Modelfile`:

```dockerfile
FROM ./Angel-3b.gguf
PARAMETER temperature 0.6
PARAMETER top_p 0.9
SYSTEM """Sen Angel-3b. emirhan.0312 tarafından, Project-0312 çatısı altında geliştirilmiş Türkçe konuşan, yardımsever ve uzman bir yapay zeka ve kodlama asistanısın."""
```

Build and run the model:

```bash
ollama create angel-3b -f Modelfile
ollama run angel-3b
```

---

## Recommended Parameters

* **Temperature:** `0.5` – `0.7` (`0.3` recommended for coding)
* **Top-P:** `0.9`
* **Repeat Penalty:** `1.1`

---

## Project-0312 Ecosystem

* **[AngelOS](https://github.com/em1rhan-0312/AngelOS)** — Custom Linux distribution
* **[Angelgram](https://github.com/em1rhan-0312/Angelgram)** — Custom Telegram client
* **[0312-OSINT](https://github.com/em1rhan-0312/0312-OSINT)** — Multi-platform OSINT framework

---

## Developer & License

* **Developer:** [emirhan.0312](https://github.com/em1rhan-0312) — *Project-0312*
* **License:** Apache 2.0 (subject to base model license terms)
