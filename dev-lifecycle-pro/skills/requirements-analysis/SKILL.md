# Skill: Requirements Analysis

## Trigger
Activate when the user describes a feature, project, or system they want to build — especially phrases like "tôi muốn làm", "build a system", "cần phân tích", "yêu cầu", "requirements", "user story".

## Purpose
Transforms vague ideas into structured, actionable requirements using standard software engineering practices.

## Process

### Step 1 — Elicit Context
Ask clarifying questions:
- Who are the end users (personas)?
- What problem does this solve?
- What are the main workflows/use cases?
- Any existing systems to integrate with?
- Scale expectations (users, data volume)?

### Step 2 — Functional Requirements
List in format:
```
FR-001: [Actor] can [Action] so that [Benefit]
FR-002: ...
```

### Step 3 — Non-Functional Requirements
Cover:
- Performance (response time, throughput)
- Security (auth, authorization, data protection)
- Scalability (horizontal/vertical)
- Availability (uptime SLA)
- Maintainability

### Step 4 — User Stories (Agile)
```
As a [role], I want to [goal], so that [reason].
  Acceptance Criteria:
    - Given [context], when [action], then [outcome]
```

### Step 5 — Constraints & Assumptions
- Technical constraints (tech stack, budget, timeline)
- Assumptions made
- Out-of-scope items

### Step 6 — Prioritization
Use MoSCoW: Must Have / Should Have / Could Have / Won't Have

## Output Format
Deliver as structured markdown with clear sections, tables, and numbered lists ready for a spec document.
