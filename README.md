# Finance Operations Assistant Agent

**Domain:** AI Agents | **Difficulty:** Intermediate

Build **Finance Operations Assistant Agent** to use an LLM with tool calling to route between an invoice calculator and an expense-policy lookup tool.

---

## Project Overview

Finance operations teams need support with routine invoice calculations and employee expense-policy queries. Build a **Finance Operations Assistant Agent** that uses a local LLM (Ollama) to select and call two defined tools—`calculate_invoice_total` and `lookup_expense_policy`—then presents the returned information in its response.

For the full specification, requirements, and allowed technology stacks, see **[REQUIREMENTS.md](./REQUIREMENTS.md)**.

---

## Repository Structure

```text
├── src/                       # Workspace for src deliverables
├── data/                      # Workspace for data deliverables
├── examples/                  # Workspace for examples deliverables
├── .github/workflows/         # Automated pre-flight deliverable & secret checks
├── REQUIREMENTS.md            # Mandatory functional & technical requirements
├── SUBMISSION.md              # Deliverables checklist, documentation & reflection template
├── setup.md                   # Tag @setup.md in your AI coding tool to load project context
├── AGENTS.md / CLAUDE.md      # Guided assistant rules & readiness check instructions
├── .env.example               # Environment variable template (do not commit .env)
└── .gitignore                 # Excludes dependencies, local secrets, and build artifacts
```

---

## Step-by-Step Implementation Guide

### 1. Fork and Clone the Repository
Create your own **public** copy of this repository on GitHub, then clone it to your machine:

```bash
git clone <your-forked-repo-url>
cd <your-repo-folder>
```

### 2. Open in Your Development Environment
Open the cloned project folder in your preferred editor or terminal:
- **VS Code / Antigravity / Cursor:** `code .` (or open the folder via **File > Open Folder**)
- **Claude Code:** Navigate to the project root in your terminal and run `claude`

### 3. Configure Environment Variables
Copy the example environment file before running or building:

```bash
cp .env.example .env
```
> Keep `.env` local—it is listed in `.gitignore` and must never be committed to GitHub.

### 4. Initialize the Guided Engineering Assistant
No manual agent setup is required. Open your AI coding chat (Antigravity, VS Code Copilot, Claude Code, or Cursor), tag **`@setup.md`** (or `#file:setup.md`), and send:

> *"Let's start building this project."*

The assistant will load the project context, ask whether you want Python (Ollama + Pydantic) or JavaScript/TypeScript from [REQUIREMENTS.md](./REQUIREMENTS.md), and guide you step-by-step without dumping complete solutions.

### 5. Build by Milestones
1. **Project Initialization & Synthetic Data:** Set up `src/`, configure `.env` from `.env.example`, and create synthetic expense policy records in `data/`.
2. **Tool Implementations & Schemas:** Implement and unit-test `calculate_invoice_total` and `lookup_expense_policy` with schema validation.
3. **Tool Definitions & Routing:** Register both tool schemas with the Ollama client and build the tool-execution loop.
4. **Final Response Synthesis:** Pass tool outputs back to the LLM to produce grounded final answers and handle invalid arguments.
5. **Example Interactions:** Save at least 4 committed transcripts (2 invoice calculations, 2 expense-policy lookups) in `examples/`.
6. **Documentation & Reflection:** Complete **Part 1 (Student Documentation)** and **Part 2 (Project Reflection)** in [SUBMISSION.md](./SUBMISSION.md). *(Part 2 must be written in your own words.)*

### 6. Run Pre-Submission Checks & Submit
1. Ask your coding assistant to **"check readiness"** or **"run pre-flight check"** to generate `SUBMISSION_CHECKLIST.md` with file-level verification.
2. Verify that `.env`, `node_modules/`, virtual environments, and build outputs are not staged for commit.
3. Commit and push your work to your **public** GitHub repository:
   ```bash
   git add .
   git commit -m "Complete Finance Operations Assistant Agent"
   git push origin main
   ```
4. Submit your public GitHub repository URL on the YAXORA platform.
