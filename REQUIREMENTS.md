# Requirements — Finance Operations Assistant Agent

**Domain:** AI Agents | **Difficulty:** Intermediate

> See [README.md](./README.md) to get started, and [SUBMISSION.md](./SUBMISSION.md) for the deliverables checklist, student documentation, and reflection questions.

---

## Project Overview
Finance operations teams need support with routine invoice calculations and employee expense-policy queries. Build a **Finance Operations Assistant Agent** that uses a local LLM (Ollama) to select and call two defined tools—`calculate_invoice_total` and `lookup_expense_policy`—then presents the returned information in its response.

---

## Recommended Tech Stack & Allowed Alternatives
- **Core Stack:** Python, Ollama (local LLM runtime), Ollama Python client, Pydantic, tool calling (two tools)
- **Allowed Alternatives:**
  - **Programming Language:** JavaScript or TypeScript
  - **Schema Validation (Python), Local LLM Runtime & LLM Client:** No approved alternative currently listed

---

## Mandatory Requirements
1. **Two Tool Specifications:** Define two tool specifications with names, descriptions, input parameters, and output formats: `calculate_invoice_total` and `lookup_expense_policy`.
2. **Invoice Calculation Tool:** Implement `calculate_invoice_total` accepting item amounts and a tax percentage, calculating and returning `subtotal`, `tax_amount`, and `grand_total`.
3. **Expense Policy Lookup Tool:** Implement `lookup_expense_policy` accepting an expense category and returning its matching policy description and reimbursement eligibility from student-created synthetic policy data.
4. **Tool-Routing Logic:** Implement agent orchestration that identifies invoice calculation requests vs. expense-policy queries, selects the corresponding tool, and passes the required input parameters.
5. **Committed Example Interactions (4+):** Commit at least **four example interactions**—two invoice calculations and two expense-policy queries—showing tool selection, tool results, and the assistant's final responses.
