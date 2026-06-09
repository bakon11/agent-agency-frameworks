# Agent Agency Blueprint: The Contract Chain Framework

## 1. Executive Summary
This document outlines the **"Auto-Think & Auto-Build"** framework, a methodology for evolving AI systems from simple prompt-response tools into fully autonomous, filesystem-backed **Agentic Operating Systems**. 

The core thesis is that true autonomy is achieved through a **"Contract Chain"**—a series of formal, structured handoffs between specialized agents that ensures "compounding judgment" rather than just increased output.

---

## 2. Core Philosophy: From Prompts to Operating Systems
Traditional AI interaction relies on "prompt chains," which are fragile and lack accountability. The Agent Agency model replaces these with an **Agency Model**:

*   **The Agency Model:** Instead of one "God-mode" AI, tasks are managed by a fleet of specialized roles.
*   **Decoupled Intelligence:** Roles are separated into **Thinking** (What to do) and **Building** (How to do it) to prevent "reckless" behavior.
*   **Accountability via Filesystem:** Every decision and transition is documented as a "Contract" (a file) in a persistent directory, creating a permanent audit trail (the "receipt").

---

## 3. The Two-Layer Architecture

To ensure rigorous control, the system is split into two functional layers:

### Layer 1: Auto-Think (The Idea-Intake Layer)
*   **Focus:** Deciding **what** is worth building.
*   **Key Agents:**
    *   **Research Agent:** Gathers evidence and monitors environmental data.
    *   **Dreamer Agent:** Identifies patterns in research to generate **Candidate Idea Contracts**.
*   **Constraint:** The Dreamer cannot approve its own ideas; a separate gatekeeper is required.

### Layer 2: Auto-Build (The Verified Build Loop)
*   **Focus:** Deciding **how** to build and verifying the result.
*   **Key Agents:**
    *   **Main Agent (The Gatekeeper):** Approves ideas and writes the **Product Plan**.
    *   **Coder Agent:** Breaks the Product Plan into a technical **Build Plan** and executes implementation.
    *   **QA Agent (The Auditor):** Independently verifies the implementation against the plan.
    *   **Retention Agent:** Manages the lifecycle of artifacts (Keep, Improve, Park, or Prune).

---

## 4. The Contract Chain (Sequence of Handoffs)
The workflow moves through a sequence of formal, versioned, and schema-validated handoffs:

| Artifact | Source Agent | Target Agent | Purpose |
| :--- | :--- | :--- | :--- |
| **Idea Contract** | Dreamer | Main | Defines the "What": Goal, Scope, Evidence. |
| **Product Plan** | Main | Coder | Defines the "How": Paths, Files, Risks. |
| **Build Plan** | Coder | Coder/System | The technical execution packet. |
| **Verification Receipt** | QA | Human/Operator | Validates implementation vs. Plan. |

---

## 5. Implementation Blueprint

### A. Directory Structure
The system distinguishes between the **Rules** (The Buildroom) and the **Work** (The Runtime).

```text
/project-root
├── /buildroom                <-- The "Rules" (Templates/Library)
│   ├── /schemas              <-- Formal JSON/Markdown structures for contracts
│   ├── /demo_room            <-- Sample successful "runs" for training
│   └── /verification_logic   <-- Custom scripts for the QA Agent to run
└── /agent-runtime            <-- The "Work" (Live Execution)
    ├── /active_missions      <-- Isolated workspace for a specific task
    │   ├── /contracts         <-- The chain of Idea $\rightarrow$ Product $\rightarrow$ Build
    │   ├── /artifacts         <-- The resulting code, data, or assets
    │   └── /receipts          <-- The QA Verification Delta reports
    └── /logs                 <-- System-wide audit trail
```

### B. The "Verification Delta" (Critical Logic)
The QA Agent does not simply check if code "works." It calculates the **Verification Delta**: the gap between the Coder's claims and the actual implementation.

**Possible Delta States:**
*   `confirmed`: Implementation perfectly matches the plan.
*   `drift`: Implementation has wandered from the intended scope.
*   `regression`: Implementation has broken existing functionality.
*   `missing_evidence`: Coder claims success but provided no verifiable proof.

---

## 6. Rules of Engagement (Guardrails)
1.  **Separation of Duty:** Dreamer $\neq$ Main; Coder $\neq$ QA.
2.  **No Silent Scope Creep:** The Coder cannot add requirements not present in the Build Plan.
3.  **Transparency:** Every meaningful build must leave a "receipt" (a persistent file).
4.  **Data Integrity:** The Runtime must remain isolated from the Buildroom templates.
