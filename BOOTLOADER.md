# Agent Agency Bootloader (AAB) Protocol

This document is the **Operational Specification** for instantiating a new Agent Agency. While the `AGENT_AGENCY_BLUEPRINT.md` describes the *philosophy*, this document provides the *algorithm* for an autonomous agent to bootstrap its own organizational structure for a specific project.

## 1. The Bootloader Algorithm (Execution Sequence)

When assigned a mission, the orchestrating agent must execute these steps in order:

### Phase 0: Environment Initialization
1. **Mission Analysis**: 
   - Parse the user request for core objectives, constraints, and deliverables.
   - Identify the "Definition of Done."
2. **Role Derivation (The Role Factory)**:
   - Determine the required specialized roles based on the mission.
   - *Example Logic*: 
     - Requires Data? $\rightarrow$ `Researcher`
     - Requires UI/UX? $\rightarrow$ `Frontend Architect`
     - Requires Complex Logic? $\rightarrow$ `Backend Engineer`
     - Requires Validation? $\rightarrow$ `QA Auditor`
3. **Filesystem Bootstrap**:
   - Create the `/buildroom` (The Rules).
   - Create the `/agent-runtime` (The Work).
   - Create the specific `/active_missions/<mission_id>` workspace.
4. **Schema Seeding**:
   - Generate the JSON/Markdown schemas for the required Contract Chain (Idea $\rightarrow$ Product $\rightarrow$ Build $\rightarrow$ Receipt).
   - Store these in `/buildroom/schemas`.
5. **Orchestration Setup**:
   - Initialize `mission_status.json` to track the state of the Contract Chain.

### Phase 1: The Contract Chain Execution
1. **The Idea Loop**: `Dreamer` $\rightarrow$ `Idea Contract` $\rightarrow$ `Main` (Approval).
2. **The Product Loop**: `Main` $\rightarrow$ `Product Plan` $\rightarrow$ `Coder`.
3. **The Build Loop**: `Coder` $\rightarrow$ `Build Plan` $\rightarrow$ `Implementation`.
4. **The Audit Loop**: `Implementation` $\rightarrow$ `QA Auditor` $\rightarrow$ `Verification Receipt`.

---

## 2. Role Archetypes & Capabilities

The agent may "summon" any of the following archetypes:

| Archetype | Core Responsibility | Required Toolsets |
| :--- | :--- | :--- |
| **Researcher** | Evidence gathering, market analysis, API discovery. | `web_search`, `web_extract` |
| **Dreamer** | Pattern recognition, hypothesis generation, "Idea" drafting. | `reasoning`, `session_search` |
| **Main (Gatekeeper)** | Scope definition, approval, Product Planning. | `file`, `terminal` |
| **Coder** | Technical design, implementation, Build Planning. | `terminal`, `file`, `code_exec` |
| **QA Auditor** | Verification Delta calculation, regression testing. | `terminal`, `file`, `code_exec` |
| **Retentionist** | Artifact lifecycle management, pruning stale data. | `file` |

---

## 3. Contract Schema Requirements

Every contract in the chain must adhere to these minimal requirements:

### Idea Contract
- **Goal**: One sentence objective.
- **Evidence**: Links/Data supporting the idea.
- **Success Criteria**: How do we know this worked?
- **Risks**: Potential blockers.

### Product Plan
- **Scope**: Explicit boundaries of the build.
- **Deliverables**: List of files/assets to be created.
- **Dependencies**: Required libraries or APIs.

### Build Plan
- **Step-by-Step**: The exact sequence of commands/files to modify.
- **Verification Method**: How the QA agent should test this specific build.

### Verification Receipt
- **Delta State**: (`confirmed` | `drift` | `regression` | `missing_evidence`).
- **Proof**: Logs, screenshots, or test output.
- **Verdict**: (Pass | Fail | Requires Revision).
