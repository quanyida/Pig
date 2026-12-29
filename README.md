# Pig 🐷

**A tiny Coding Agent built with Python.**

Pig is a miniature, learning-oriented Coding Agent inspired by [Pi](https://github.com/badlogic/pi-mono). The goal is to understand the essential mechanics behind an agent rather than build a production-ready coding assistant.

## V0.1 — Minimal tool version

The first version deliberately starts with **one tool: `bash`**.

Why only Bash? A shell can already inspect files, search code, edit files, run tests, and invoke development tools. Starting with one general-purpose capability keeps the Agent Loop easy to understand. Dedicated tools such as `read`, `edit`, and `write` can be introduced later to improve control and usability.

### Learning goals

- The Agent Loop: model request → tool call → tool result → next model request.
- Tool Calling: describe a tool to the model and dispatch its requested call.
- Harness basics: execute commands, capture output, and enforce a timeout.
- Separation of concerns: keep the loop independent from the tool implementation.

## Quick start

Requires Python 3.10+.

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
source .venv/bin/activate
pip install -r requirements.txt
```

Set the model endpoint and API key in your environment (an OpenAI-compatible endpoint is supported):

```bash
export OPENAI_API_KEY="your-api-key"
export OPENAI_BASE_URL="https://api.openai.com/v1"
export PIG_MODEL="gpt-4.1-mini"
```

Run:

```bash
python pig.py
```

## Safety note

V0.1 executes shell commands with the permissions of the current operating-system user. It is intended for learning in a disposable project directory, **not** for running against sensitive files or production systems. The timeout limits execution time; it is not a security sandbox.

## Roadmap

- [x] V0.1: minimal Agent Loop + Bash tool
- [ ] V0.2: tool registry and plugin lifecycle
- [ ] V0.3: permission hooks and safer execution boundaries
- [ ] V0.4: read/edit/write tools
- [ ] V0.5: tracing and conversation persistence
- [ ] V0.6: Skills and context management

## Project principle

Keep each iteration small. Every version should introduce one important concept with as little code as practical.
