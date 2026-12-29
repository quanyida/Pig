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
# Windows PowerShell: .venv\Scripts\Activate.ps1
# Linux/macOS:
source .venv/bin/activate
pip install -r requirements.txt
```

### Shell requirement

Pig executes Bash consistently across platforms:
- **Windows:** install [Git for Windows](https://git-scm.com/download/win). Pig searches for Git Bash automatically.
- **Linux/macOS:** Pig uses Bash found on `PATH`.

If Bash is installed in a custom location, set `PIG_BASH_PATH` to its executable.

Windows PowerShell example:

```powershell
$env:OPENAI_API_KEY="your-api-key"
$env:OPENAI_BASE_URL="https://api.openai.com/v1"
$env:PIG_MODEL="gpt-4.1-mini"
# Optional if Bash is not on PATH:
$env:PIG_BASH_PATH="C:\Program Files\Git\bin\bash.exe"
python pig.py
```

Linux/macOS example:

```bash
export OPENAI_API_KEY="your-api-key"
export OPENAI_BASE_URL="https://api.openai.com/v1"
export PIG_MODEL="gpt-4.1-mini"
python pig.py
```

## Safety note

V0.1 automatically executes model-requested shell commands by default, using the permissions of the current operating-system user. Set `PIG_REQUIRE_APPROVAL=true` to ask before each command. The timeout limits execution time; it is not a security sandbox. Run Pig only in a trusted project directory and avoid sensitive files or production systems.

## Roadmap

- [x] V0.1: minimal Agent Loop + Bash tool
- [ ] V0.2: tool registry and plugin lifecycle
- [ ] V0.3: permission hooks and safer execution boundaries
- [ ] V0.4: read/edit/write tools
- [ ] V0.5: tracing and conversation persistence
- [ ] V0.6: Skills and context management

## Project principle

Keep each iteration small. Every version should introduce one important concept with as little code as practical.
