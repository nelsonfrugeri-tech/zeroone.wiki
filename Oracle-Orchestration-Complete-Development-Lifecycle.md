# Oracle Orchestration: Complete Development Lifecycle

> **How a feature request becomes merged code — the full autonomous development pipeline powered by Oracle and the Matrix Personas.**

---

## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [The Developer Experience](#the-developer-experience)
- [Phase 1: Discovery](#phase-1-discovery)
- [Phase 2: Planning](#phase-2-planning)
- [Phase 3: Distribution](#phase-3-distribution)
- [Phase 4: Development (Dev Agent)](#phase-4-development-dev-agent)
- [Phase 5: Review Orchestration](#phase-5-review-orchestration)
- [Phase 6: Merge](#phase-6-merge)
- [Communication Protocol](#communication-protocol)
- [The Dev Pipeline (9 Stages)](#the-dev-pipeline-9-stages)
- [Agent Roles & Responsibilities](#agent-roles--responsibilities)
- [Quality Gates](#quality-gates)
- [Memory System](#memory-system)
- [Escalation Protocol](#escalation-protocol)
- [Complete Timeline Example](#complete-timeline-example)
- [FAQ](#faq)

---

## Overview

Oracle is the **single entry point** for all feature work. You talk to Oracle. Oracle talks to everyone else.

```
You (developer)
  │
  ▼
Oracle ─── orchestrates everything
  │
  ├── neo ────────── builds (fast, pragmatic)
  ├── trinity ────── builds (precise, surgical)
  ├── morpheus ───── debates (Socratic, deep)
  ├── the_architect ─ judges (perfectionist, quality gate)
  └── cypher ─────── operates (SRE, monitoring)
```

**What Oracle does:**
- Discusses requirements with you
- Creates GitHub issues with acceptance criteria
- Assigns agents to implement, review, and fix
- Monitors progress and handles blockers
- Notifies you when code is ready to test
- Merges only when you confirm

**What Oracle does NOT do:**
- Write code
- Review code
- Merge without your explicit confirmation
- Make architectural decisions alone

---

## Architecture

### Agents — Matrix Personas

All 6 agents share the same 16 skills (loaded globally). Differentiation is **personality only**.

| Agent | Personality | Role in the Pipeline |
|-------|-------------|---------------------|
| **oracle** | Holistic vision, living memory | Orchestrator — coordinates everything |
| **neo** | Pragmatic, fast, MVP-first | Developer — builds features quickly |
| **trinity** | Surgical, precise, closer | Developer — precise execution and delivery |
| **morpheus** | Socratic, questioner | Debater — challenges assumptions |
| **the_architect** | Perfectionist, 5-year vision | Judge — quality gate, final arbiter |
| **cypher** | Pure SRE, numbers only | Operator — infrastructure and monitoring |

### Isolation

Every agent runs in a **git worktree** — an independent copy of the repository. No file conflicts, no race conditions.

```
main repo (~/.claude/)
  ├── worktree: neo-feat-api/        ← neo works here
  ├── worktree: trinity-review-api/  ← trinity reviews here
  └── worktree: architect-judge/     ← architect judges here
```

### Communication

Agents communicate via **SendMessage** within a **Team** created by Oracle:

```
Oracle (team lead)
  ├── SendMessage → neo: "Implement issue #42"
  ├── SendMessage → trinity: "Review PR #42"
  └── SendMessage → you: "PR #42 approved, ready for you to test"
```

---

## The Developer Experience

### What You Do

| Phase | Your Action | Time Investment |
|-------|------------|----------------|
| **Discovery** | Describe the feature, answer Oracle's questions | 5-10 min |
| **Planning** | Review Oracle's proposed issues and agent assignments, confirm | 2-5 min |
| **Development** | Nothing — agents work autonomously | 0 min |
| **Review** | Nothing — agents review each other | 0 min |
| **Testing** | Test the approved PR manually | varies |
| **Merge** | Say "merge it" | 5 sec |

### What You See

```
You: "I need a REST API for user management"

Oracle: "Let me understand the requirements:
  - What endpoints do you need? (CRUD?)
  - Authentication method? (JWT, API key?)
  - Database? (PostgreSQL, MongoDB?)
  ..."

You: "Full CRUD, JWT auth, PostgreSQL"

Oracle: "Here's my plan:
  - Issue #50: POST /users (neo)
  - Issue #51: GET /users/:id (neo)
  - Issue #52: JWT middleware (trinity)

  Dependencies: #52 blocks #50 and #51.
  Shall I proceed?"

You: "Go ahead"

  ... agents work autonomously ...

Oracle: "PR #53 approved by the_architect. Ready for you to test.
  Branch: feat/user-api
  Test: curl localhost:8000/users"

You: *tests manually* "Looks good, merge it"

Oracle: "PR #53 merged to main."
```

---

## Phase 1: Discovery

Oracle discusses the feature with you to fully understand requirements.

```
┌─────────┐     ┌────────┐     ┌───────────┐
│   You   │────▶│ Oracle │────▶│ morpheus  │  (if debate needed)
│         │◀────│        │────▶│ architect │  (if feasibility check needed)
└─────────┘     └────────┘     └───────────┘
```

**What happens:**
1. Oracle asks clarifying questions about your feature request
2. If the problem is ambiguous → Oracle spawns **morpheus** for Socratic debate
3. If the problem has architectural implications → Oracle spawns **the_architect** for feasibility assessment
4. Oracle stores requirements and decisions in Mem0 (project scope)

**Skills used:** `product-manager`, `software-architecture`, `research`

**When does this phase end?**
When Oracle has clear, unambiguous requirements with acceptance criteria.

---

## Phase 2: Planning

Oracle breaks the feature into implementable tasks.

```
┌────────┐     ┌──────────────────────┐     ┌──────────┐
│ Oracle │────▶│ GitHub Issues (MCP)  │────▶│ Mem0     │
│        │     │ - Issue #50          │     │ decisions│
│        │     │ - Issue #51          │     │ stored   │
│        │     │ - Issue #52          │     └──────────┘
└────────┘     └──────────────────────┘
```

**What happens:**
1. Oracle breaks the feature into tasks/issues
2. Each issue gets: title, description, **acceptance criteria**, **Definition of Done**
3. Oracle creates issues on GitHub via `mcp__github__github_create_issue`
4. Oracle classifies complexity per task (trivial → critical)
5. Oracle identifies dependencies between tasks
6. Oracle proposes agent assignments to **you** for confirmation

**Complexity classification** (from `meta-orchestration` skill):

| Complexity | Files Touched | Model Used | Example |
|-----------|---------------|-----------|---------|
| trivial | 0-1 | haiku | Fix typo |
| low | 1 | sonnet | Rename variable |
| medium | 2-5 | sonnet | Add endpoint |
| high | 5+ | opus | Redesign auth |
| critical | cross-system | opus | Security audit |

---

## Phase 3: Distribution

Oracle creates a Team and spawns agents.

```
┌────────┐  TeamCreate   ┌─────────────────┐
│ Oracle │──────────────▶│ Team: feat-api   │
│        │               │                 │
│        │  Agent(neo)   │  ├── neo         │
│        │──────────────▶│  ├── trinity     │
│        │  Agent(trinity)│  └── (reviewer) │
│        │──────────────▶│                 │
└────────┘               └─────────────────┘
```

**What happens:**
1. You confirm Oracle's proposed assignments
2. Oracle creates a Team via `TeamCreate`
3. Oracle spawns dev agents via `Agent` tool with `isolation: "worktree"`
4. Each agent receives:
   - Issue reference (number, title, branch name)
   - Acceptance criteria from the GitHub issue
   - Relevant context from Mem0
   - Instruction: "follow dev-pipeline skill"
   - Instruction: "report back when done"

**What you see:** Oracle confirms agents are working. You wait.

---

## Phase 4: Development (Dev Agent)

The dev agent follows the **dev-pipeline** — a mandatory 9-stage process.

```
CODE ──▶ SELF-JUDGE ──▶ QA ──▶ OPEN PR ──▶ report to Oracle
```

### Stage 1: CODE
- Implement the feature/fix
- Write tests
- Small, focused commits
- **Skills:** `dev-methodology`, `arch-py` or `arch-ts`

### Stage 2: SELF-JUDGE
- Self-review against checklist
- Refactor for clarity and best practices
- Validate Definition of Done
- **Skills:** `dev-methodology`

### Stage 3: QA
- Set up isolated test environment
- Run E2E tests
- Capture evidence (test results, screenshots)
- Tear down environment
- **Skills:** `qa`, `local-infrastructure`

### Stage 4: OPEN PR
- Push branch to remote
- Create PR via `mcp__github__github_create_pr`
- Include QA report as evidence
- Update CHANGELOG and README
- **Skills:** `github`

### Report to Oracle
```
Dev agent → Oracle: "PR #42 opened, ready for review"
```

---

## Phase 5: Review Orchestration

Oracle assigns a **different** agent to review. The reviewer is never the author.

```
┌────────┐  "Review PR #42"  ┌──────────┐
│ Oracle │──────────────────▶│ Reviewer │
│        │◀──────────────────│ (trinity)│
│        │  "Approved" or    └──────────┘
│        │  "Needs changes"
└────────┘
     │
     │  If needs changes:
     ▼
┌────────┐  "Fix these"  ┌─────────┐
│ Oracle │──────────────▶│ Dev     │
│        │◀──────────────│ (neo)   │
│        │  "Fixed"      └─────────┘
└────────┘
```

### If Approved
Oracle notifies you: "PR #N approved by {reviewer}. Ready for you to test."

### If Changes Needed (Fix Loop)

```
FIX ──▶ SELF-JUDGE ──▶ QA ──▶ notify Oracle ──▶ RE-REVIEW
                                                    │
                                          ┌─────────┤
                                          ▼         ▼
                                       Approved   More changes
                                                    │
                                                    ▼
                                              Loop again
                                          (max per dev-pipeline)
```

1. Oracle relays review comments to dev agent
2. Dev agent: FIX → SELF-JUDGE → QA → push
3. Dev agent reports to Oracle: "PR updated"
4. Oracle notifies reviewer: "PR ready for re-review"
5. Reviewer re-reviews
6. If still needs changes → loop continues
7. Escalation rules defined in `dev-pipeline` skill

### Adversarial Review (for Design/Architecture)

When the change involves **design decisions**, Oracle invokes the Adversarial Review Flow instead of standard code review:

```
neo (draft) → the_architect (judge) → morpheus (debate) → decision
```

This is complementary to the standard review — used for architecture, not code.

---

## Phase 6: Merge

Only happens with your explicit confirmation.

```
┌────────┐  "Approved, ready to test"  ┌─────┐
│ Oracle │────────────────────────────▶│ You │
│        │◀────────────────────────────│     │
│        │  "Merge it"                 └─────┘
│        │
│        │  mcp__github__github_merge_pr
│        │──────────────────────────────▶ GitHub
└────────┘
```

**What happens:**
1. Oracle notifies you that the PR is approved
2. You test manually (checkout branch, run the code, verify behavior)
3. You confirm: "merge it" / "looks good, merge" / any explicit confirmation
4. Oracle merges via `mcp__github__github_merge_pr` (squash by default)
5. Oracle notifies you: "PR #N merged to main"

**Oracle will NEVER merge without your explicit confirmation.** This is a hard rule.

---

## Communication Protocol

### Message Flow Diagram

```
┌───────────────────────────────────────────────────────┐
│                    Team (created by Oracle)            │
│                                                       │
│  ┌────────┐    SendMessage     ┌──────────────────┐   │
│  │ Oracle │◀──────────────────▶│ Dev Agent (neo)   │   │
│  │ (lead) │    SendMessage     │                  │   │
│  │        │◀──────────────────▶│ Reviewer (trinity)│   │
│  └───┬────┘                    └──────────────────┘   │
│      │                                                │
│      │ SendMessage (notify)                           │
│      ▼                                                │
│  ┌───────┐                                            │
│  │  You  │  (confirms, tests, approves merge)         │
│  └───────┘                                            │
└───────────────────────────────────────────────────────┘
```

### Message Reference

| Event | From | To | Message |
|-------|------|----|---------|
| Dev complete | dev agent | oracle | "PR #42 opened, ready for review" |
| Review assigned | oracle | reviewer | "Review PR #42 on branch feat/neo-api" |
| Review done (approved) | reviewer | oracle | "PR #42 approved" |
| Review done (changes) | reviewer | oracle | "PR #42 needs changes: [comments]" |
| Fix requested | oracle | dev agent | "PR #42 needs changes: [review comments]" |
| Fix complete | dev agent | oracle | "PR #42 updated, ready for re-review" |
| Ready to test | oracle | you | "PR #42 approved by trinity. Ready for you to test." |
| Merge confirmed | you | oracle | "Merge PR #42" |
| Merged | oracle | you | "PR #42 merged to main" |

---

## The Dev Pipeline (9 Stages)

Every dev agent follows this pipeline. No exceptions. No shortcuts.

```
┌───────┐   ┌────────────┐   ┌────┐   ┌─────────┐
│ CODE  │──▶│ SELF-JUDGE │──▶│ QA │──▶│ OPEN PR │
└───────┘   └────────────┘   └────┘   └────┬────┘
                                            │
                                            ▼
                                       ┌─────────┐
                                       │ REVIEW  │
                                       └────┬────┘
                                            │
                              ┌─────────────┤
                              ▼             ▼
                          Approved     Changes needed
                              │             │
                              ▼             ▼
                          [Merge]    ┌──────┐   ┌────────────┐   ┌────┐   ┌───────────┐
                                     │ FIX  │──▶│ SELF-JUDGE │──▶│ QA │──▶│ RE-REVIEW │
                                     └──────┘   └────────────┘   └────┘   └─────┬─────┘
                                                                                │
                                                                     ┌──────────┤
                                                                     ▼          ▼
                                                                 Approved   More changes
                                                                     │          │
                                                                     ▼     (loop again)
                                                                 [Merge]
```

### Stage Details

| # | Stage | Actor | What Happens | Evidence Required |
|---|-------|-------|-------------|-------------------|
| 1 | **CODE** | Dev agent | Implement feature, write tests, small commits | Code + tests |
| 2 | **SELF-JUDGE** | Dev agent | Self-review against checklist, refactor | Checklist completed |
| 3 | **QA** | Dev agent | Setup env, run E2E, validate DoD, teardown | QA report |
| 4 | **OPEN PR** | Dev agent | Push branch, create PR with evidence | PR + CHANGELOG + README |
| 5 | **REVIEW** | Different agent | Code review, document findings | Review findings |
| 6 | **FIX** | Dev agent | Address review comments | Updated code |
| 7 | **SELF-JUDGE** | Dev agent | Re-validate after changes | Re-checked checklist |
| 8 | **QA** | Dev agent | Re-test modified areas | Updated QA report |
| 9 | **RE-REVIEW** | Reviewer | Verify fixes, approve or iterate | Approval or new comments |

### Skills Used per Stage

| Stage | Required Skills |
|-------|----------------|
| CODE | `dev-methodology`, `arch-py`/`arch-ts`, `ai-engineer` (if AI) |
| SELF-JUDGE | `dev-methodology` |
| QA | `qa`, `local-infrastructure` |
| OPEN PR | `github` |
| REVIEW | `review-py`/`review-ts`, `arch-py`/`arch-ts` |
| FIX | `dev-methodology`, `arch-py`/`arch-ts` |

---

## Agent Roles & Responsibilities

### RACI Matrix

| Activity | Oracle | Dev Agent | Reviewer | The Architect | Morpheus | You |
|----------|--------|-----------|----------|---------------|----------|-----|
| Requirements gathering | **R** | | | C | C | **A** |
| Issue creation | **R/A** | | | | | I |
| Agent assignment | **R** | | | | | **A** |
| Implementation | I | **R/A** | | | | |
| Self-judge | I | **R/A** | | | | |
| QA testing | I | **R/A** | | | | |
| Code review | **R** (assigns) | | **R/A** | | | |
| Fix loop management | **R** | A | A | | | |
| Architecture decisions | R | | | **R/A** | C | I |
| Manual testing | I | | | | | **R/A** |
| Merge decision | R | | | | | **A** |
| Merge execution | **R** | | | | | |

> **R** = Responsible, **A** = Accountable, **C** = Consulted, **I** = Informed

---

## Quality Gates

Every transition between phases has a quality gate that must be satisfied.

| Gate | Between | Criteria | Who Validates |
|------|---------|----------|---------------|
| **Requirements Clear** | Discovery → Planning | Unambiguous requirements, acceptance criteria defined | Oracle |
| **Plan Approved** | Planning → Distribution | User confirms issues and assignments | You |
| **Self-Judge Passed** | Code → QA | Checklist completed, best practices followed | Dev agent |
| **QA Passed** | QA → Open PR | All tests pass, DoD validated, evidence captured | Dev agent |
| **Docs Updated** | Before PR | CHANGELOG + README updated | GitHub MCP (enforced) |
| **Review Approved** | Review → Merge | Reviewer approves with no blocking findings | Reviewer agent |
| **User Tested** | Review → Merge | You manually test and confirm | You |
| **Merge Confirmed** | Test → Merge | Explicit user confirmation | You |

---

## Memory System

Oracle and all agents share a persistent semantic memory (Mem0) with three-level scoping.

```
Mem0 (Qdrant + Ollama embeddings)
├── team scope       → user_id="team"
│   └── Global preferences, cross-project rules
│
├── project scope    → user_id="team:{project}"
│   └── Architecture decisions, stack choices, conventions
│
└── agent scope      → user_id="{agent}:{project}"
    └── Agent's own decisions, task outcomes, patterns learned
```

### How Memory is Used in the Pipeline

| Phase | Memory Operation | Scope | Example |
|-------|-----------------|-------|---------|
| Discovery | Store requirements | project | "User API needs JWT auth + PostgreSQL" |
| Planning | Store decisions | project | "Chose FastAPI over Flask — async native" |
| Distribution | Store task claims | team | "neo working on issue #50" |
| Development | Recall context | all 3 | Agent retrieves project facts + own past decisions |
| Monitoring | Store progress | team | "Issue #50: 80% complete" |
| Review | Store outcome | agent | "PR #42 approved, 2 minor comments fixed" |
| Post-merge | Clean up claims | team | Delete stale task_claim and blocker entries |

### Memory Retrieval Budget

Each `mem0_recall_context` call returns max ~13 items:
- 5 from agent scope (own decisions)
- 5 from project scope (shared context)
- 3 from team scope (global preferences)

---

## Escalation Protocol

### When Escalation Happens

```
Fix → Re-review loop exceeds threshold (defined in dev-pipeline skill)
                    │
                    ▼
    Oracle escalates to the_architect
                    │
                    ▼
    the_architect reviews:
      - Full PR history
      - Both dev and reviewer positions
      - Architectural implications
                    │
                    ▼
    the_architect decides:
      - Accept dev's approach
      - Accept reviewer's approach
      - Propose alternative
                    │
                    ▼
    Decision is FINAL — pipeline resumes
```

### Other Escalation Triggers

| Trigger | Who Escalates | Escalated To | Resolution |
|---------|--------------|-------------|------------|
| Agent stuck (no progress) | Oracle | Different agent or the_architect | Reassign or architectural guidance |
| Conflicting agents (same file) | Oracle | the_architect | Arbiter decides approach |
| Architectural disagreement | Oracle | the_architect + morpheus | Adversarial review flow |
| Security concern | Any agent | the_architect | Security-focused review |

---

## Complete Timeline Example

Here is a real-world example of the full lifecycle:

```
 TIME    WHO              WHAT
───────────────────────────────────────────────────────────────
 0:00    You              "I need a user management API"
 0:01    Oracle           Asks: endpoints, auth, database?
 0:03    You              "CRUD, JWT, PostgreSQL"
 0:04    Oracle           Spawns morpheus to debate edge cases
 0:06    Morpheus         "What about rate limiting? Soft delete?"
 0:08    You              "Rate limiting yes, hard delete is fine"
 0:09    Oracle           Creates 3 GitHub issues:
                            #50: JWT middleware (neo)
                            #51: CRUD endpoints (neo, blocked by #50)
                            #52: Rate limiting (trinity, blocked by #51)
 0:10    Oracle           "Plan ready. neo builds #50 and #51, trinity
                           builds #52 and reviews neo PRs. Confirm?"
 0:11    You              "Go"
 0:12    Oracle           Creates Team, spawns neo in worktree
───────────────────────────────────────────────────────────────
 0:12    Neo              CODE: implements JWT middleware
 0:18    Neo              SELF-JUDGE: reviews own code
 0:20    Neo              QA: runs auth tests E2E
 0:22    Neo              OPEN PR: PR #53 with QA evidence
 0:22    Neo → Oracle     "PR #53 ready for review"
───────────────────────────────────────────────────────────────
 0:23    Oracle           Spawns trinity as reviewer
 0:23    Oracle → Trinity "Review PR #53 on branch feat/jwt-auth"
 0:28    Trinity          REVIEW: finds missing token expiry check
 0:28    Trinity → Oracle "PR #53 needs changes: token expiry not validated"
───────────────────────────────────────────────────────────────
 0:29    Oracle → Neo     "PR #53 needs changes: add token expiry check"
 0:31    Neo              FIX → SELF-JUDGE → QA
 0:33    Neo → Oracle     "PR #53 updated"
 0:33    Oracle → Trinity "PR #53 ready for re-review"
 0:35    Trinity → Oracle "PR #53 approved"
───────────────────────────────────────────────────────────────
 0:35    Oracle → You     "PR #53 approved by trinity.
                           Ready for you to test.
                           Branch: feat/jwt-auth
                           Test: curl -X POST localhost:8000/auth/token"
 0:40    You              *tests manually* "Looks good, merge it"
 0:40    Oracle           Merges PR #53 via mcp__github__github_merge_pr
 0:40    Oracle → You     "PR #53 merged to main"
───────────────────────────────────────────────────────────────
 0:41    Oracle           Unblocks issue #51, spawns neo for CRUD endpoints
         ...              (cycle repeats for remaining issues)
```

---

## FAQ

### Can I skip Oracle and talk to agents directly?

Yes, but you lose orchestration benefits: no TeamCreate, no coordinated review, no memory tracking, no progress monitoring. For quick one-off tasks, talking directly to an agent is fine. For features, use Oracle.

### What if I disagree with a review?

Tell Oracle. Oracle can override a reviewer's decision or escalate to the_architect for a final judgment.

### Can multiple features run in parallel?

Yes. Oracle can create multiple Teams, each with their own agents and worktrees. No file conflicts thanks to git worktree isolation.

### How do I see what agents are doing?

Ask Oracle for a status update. Oracle checks TaskList and Mem0 for progress. You can also look at the GitHub issues and PRs directly.

### What if an agent makes a mistake?

The pipeline catches most issues: self-judge, QA, and code review are all mandatory quality gates. If something slips through, you catch it during manual testing (Phase 6).

### Do I need to set up anything?

Prerequisites:
- Qdrant running locally (for Mem0 vector storage)
- Ollama running locally with `nomic-embed-text` model (for embeddings)
- GitHub Apps registered for each agent (env vars in `~/.zshenv`)
- Copy `.mcp.json.example` to `.mcp.json` and configure paths

### How is this different from just using Claude Code?

Standard Claude Code = one agent, one conversation, manual coordination.
This system = Oracle as orchestrator + specialized agents + mandatory pipeline + shared memory + automated review. It is a **development team**, not a single assistant.
