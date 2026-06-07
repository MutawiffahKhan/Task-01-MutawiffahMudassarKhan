# Task-01-MutawiffahMudassarKhan

# 🤖 WizBot — Rule-Based AI Chatbot

> **DecodeLabs · Project 1 · Batch 2026**

WizBot is a Python-powered, rule-based conversational chatbot built without any machine learning. It uses a structured knowledge base and keyword matching to hold natural, friendly conversations right in your terminal.

---

## ✨ Features

- **Multi-response variety** — randomized replies to keep conversations fresh
- **Exact & partial matching** — full-phrase lookup with keyword fallback
- **Utility commands** — live time and date retrieval
- **Typewriter effect** — character-by-character output for a natural feel
- **Graceful exit** — handles `quit`, `Ctrl+C`, and EOF cleanly
- **Chat counter** — tracks how many messages were sent per session

---

## 🚀 Getting Started

### Prerequisites

- Python 3.x (no external libraries required — uses only the standard library)

### Run the bot

```bash
python wizzbot.py
```

---

## 💬 Usage

Once launched, just type and press **Enter** to chat.

| Command | Response |
|---|---|
| `help` | Lists available commands |
| `commands` | Shows command reference |
| `time` | Displays current time |
| `date` | Displays today's date |
| `joke` | Tells a programming joke |
| `fact` | Shares a tech fact |
| `quit` / `exit` / `q` | Ends the session |

**Example session:**
```
You: hello
WizBot: Hey there! 👋 How can I help you today?

You: tell me a joke
WizBot: Why did the Python programmer go broke? Because he kept using all his cache! 💸😂

You: what is ai
WizBot: AI stands for Artificial Intelligence — machines that simulate human-like thinking! 🧠

You: quit
WizBot: Goodbye! 👋 We chatted 3 time(s). Come back soon!
```

---

## 🏗️ How It Works

WizBot follows a simple three-stage lookup pipeline:

```
User Input
    │
    ▼
1. Special Commands   →  time, date
    │
    ▼
2. Exact Match        →  responses{} dictionary
    │
    ▼
3. Keyword Match      →  keywords{} dictionary (partial match)
    │
    ▼
4. Fallback           →  random "I don't know" response
```

All responses are stored in plain Python dictionaries. No ML, no APIs, no dependencies.

---

## 📁 Project Structure

```
wizzbot.py          # Main chatbot script (single file)
README.md           # This file
```

---

## 🛠️ Customization

**Add a new topic** — append to the `responses` dict:
```python
"what is numpy": ["NumPy is a Python library for numerical computing! 🔢"],
```

**Add a keyword fallback** — append to the `keywords` dict:
```python
"data": ["Data is the fuel of AI! 📊 Learn to work with it well."],
```
