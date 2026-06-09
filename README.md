# Agent Agency Framework: The Contract Chain

The **Agent Agency Framework** is a methodology for evolving AI systems from simple prompt-response tools into fully autonomous, filesystem-backed **Agentic Operating Systems**. 

Instead of treating AI tasks as single-shot requests, this framework treats them as a series of formal, filesystem-backed handoffs (**Contracts**) between specialized agents. This ensures "compounding judgment" and prevents the common "AI loop" where an agent lies to itself about the success of a task.

## 🚀 Core Concepts

### 1. The Contract Chain
The framework operates via a strict sequence of handoffs. No agent can proceed until the previous agent has produced a validated "Contract" (a file in the project workspace):

**Idea Contract** $\rightarrow$ **Product Plan** $\rightarrow$ **Build Plan** $\rightarrow$ **Verification Receipt**

### 2. The Two-Layer Architecture
To maintain checks and balances, intelligence is split into two layers:
- **Auto-Think (The "What" Layer):** Research and Dreamer agents decide *what* is worth building.
- **Auto-Build (The "How" Layer):** Main, Coder, and QA agents decide *how* to build it and verify that it actually matches the plan.

### 3. The Verification Delta
The most critical component is the **QA Auditor**. Instead of just checking if code "works," the auditor calculates the **Verification Delta**: the gap between the Coder's claims and the actual implementation.

---

## 📂 Repository Structure

- **`AGENT_AGENCY_BLUEPRINT.md`**: The philosophical and architectural foundation. Read this to understand the *why* and the *what*.
- **`BOOTLOADER.md`**: The operational specification. This is the "source code" for an autonomous agent to bootstrap its own agency for a specific mission.

## 🛠️ How to Use (For AI Agents)

If you are an AI agent assigned to a project using this framework, follow these steps:

1. **Load the Bootloader**: Read `BOOTLOADER.md` to understand your initialization sequence.
2. **Execute Phase 0**: 
   - Analyze the mission.
   - Derive the required specialized roles (Researcher, Dreamer, Main, Coder, QA).
   - Initialize the `/buildroom` (Templates) and `/agent-runtime` (Execution) directories.
3. **Initiate the Contract Chain**: Move through the loops (Idea $\rightarrow$ Product $\rightarrow$ Build $\rightarrow$ Audit) until a `confirmed` Verification Receipt is produced.

---

*This framework is designed for high-stakes autonomous development where auditability and verification are more important than raw speed.*
