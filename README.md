# 🚀 DailyDebrief

**DailyDebrief** is a local-first telemetry pipeline that acts like a "flight data recorder" for your coding sessions. It automatically aggregates your activity from Git and your filesystem, then uses a local LLM (via Ollama) to generate a concise, 5-line summary of your workday.

---

## 🛠️ Features

* **Git Telemetry**: Automatically extracts commit summaries from the last 24 hours using `GitPython`.
* **File Tracking**: Scans your project for modified files via `pathlib` to identify active work zones.
* **Local AI Summarization**: Uses **Ollama** to process data privately on your machine—no cloud API keys required.
* **Rich Terminal UI**: Displays a clean, formatted debrief panel using the `rich` library.

---

## 🏗️ Tech Stack

* **Ollama**: Local LLM orchestration.
* **GitPython**: Interface for Git repository data.
* **Pathlib**: Modern filesystem path manipulation.
* **Rich**: Terminal formatting and progress visualization.

---

## 📋 Prerequisites

1.  **Ollama Installed**: [Download Ollama](https://ollama.com/) and ensure the service is running.
2.  **A Local Model**: This script is optimized for `qwen2.5:3b` or `gemma3:1b`.
    ```bash
    ollama pull qwen2.5:3b
    ```
3.  **Python 3.8+**: Ensure you are using a modern Python environment.

---

## 🚀 Getting Started

### 1. Install Dependencies
Run the following command in your terminal:
```bash
pip install gitpython rich requests