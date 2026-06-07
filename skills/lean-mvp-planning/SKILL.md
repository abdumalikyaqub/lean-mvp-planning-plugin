# Lean MVP Planning — From Idea to Development

This is a comprehensive skill for AI coding agents that guides the process of transforming a raw product idea into a development-ready state. It follows **Lean Startup**, **Agile**, and **Scrum** principles to create just enough documentation to start building an MVP.

## When to Use This Skill

Use this skill when:
- The user has a product idea but no documentation or plans
- The user asks to "plan a project from scratch"
- The user wants to create BRD, PRD, Architecture docs for a new product
- The user mentions "MVP planning", "project planning", "from idea to development"
- The user wants to follow Lean Startup methodology for a new product

## Philosophy

| Principle | Application |
|-----------|-------------|
| **Lean Startup** | Build → Measure → Learn. Create minimum documentation, validate hypotheses |
| **Agile** | Incremental delivery, adapt to feedback |
| **Scrum** | Sprint-based work, backlog management |
| **NOT Waterfall** | Documents are "good enough", not perfect. Iterate fast |

## Process Overview

```
Idea → Discovery → BRD → PRD → Architecture → Development
         ↑________________________________↓ (Feedback Loop)
```

The process consists of **4 phases** before development starts. Each phase produces specific artifacts. The agent should guide the user through each phase interactively, asking questions and gathering input before creating documents.

---

## Phase 1: Discovery & Research

### Goal
Understand the market, target audience, and formulate a value proposition.

### Steps

1. **Market Research** — Search the web for:
   - Market size and growth trends
   - Key competitors and their market share
   - Competitor strengths and weaknesses
   - User pain points with existing solutions (reviews, complaints)
   - Industry trends and opportunities

2. **Ask Key Questions** — Gather from user:
   - Target market/region
   - Product niche (specific or universal)
   - Product format (digital, physical, service)
   - Team size
   - Budget constraints
   - Technical preferences/experience

3. **Create Competitive Analysis** — Document: `docs/01-discovery/competitive-analysis.md`
   - Market overview with key metrics
   - Competitor map (direct and indirect)
   - User pain points analysis
   - SWOT analysis
   - Strategic opportunities

4. **Create Lean Canvas** — Document: `docs/01-discovery/lean-canvas.md`

### Lean Canvas Template

The Lean Canvas replaces a traditional business plan. It's a **one-page business model**:

```
┌──────────────┬──────────────┬──────────────┬──────────────┐
│ PROBLEM      │ SOLUTION     │ UNIQUE VALUE │ UNFAIR       │
│              │              │ PROPOSITION  │ ADVANTAGE    │
│ Top 3        │ Top 3        │              │              │
│ problems     │ features     │ Single clear │ Something    │
│              │              │ message      │ hard to      │
│              │              │              │ copy         │
│              │              │              │              │
├──────────────┼──────────────┤              ├──────────────┤
│ KEY METRICS  │ CHANNELS     │              │ CUSTOMER     │
│              │              │              │ SEGMENTS     │
│ Key numbers  │ Path to      │              │              │
│ to measure   │ customers    │              │ Target users │
│              │              │              │ (early       │
│              │              │              │ adopters)    │
├──────────────┴──────────────┼──────────────┴──────────────┤
│ COST STRUCTURE              │ REVENUE STREAMS             │
│                             │                             │
│ Fixed and variable costs    │ Revenue model               │
└─────────────────────────────┴─────────────────────────────┘
```

Each Lean Canvas block must include:

| Block | What to Include |
|-------|-----------------|
| **Problem** | 3 specific problems validated by research (not assumptions) |
| **Customer Segments** | Early adopters with demographics + pain description |
| **Unique Value Proposition** | One clear sentence: why choose us? |
| **Solution** | How we solve each problem (mapped to Problems) |
| **Channels** | Free/organic first, paid later |
| **Revenue Streams** | MVP model + future models |
| **Cost Structure** | Infrastructure, development time, marketing |
| **Key Metrics** | 3-5 measurable KPIs with target values |
| **Unfair Advantage** | Something competitors can't easily replicate |

### Deliverables
- `docs/01-discovery/competitive-analysis.md`
- `docs/01-discovery/lean-canvas.md`

### Exit Criteria
All open questions resolved. Lean Canvas approved by user.

---

## Phase 2: BRD — Business Requirements Document

### Goal
Capture high-level business requirements. In Lean/Agile, BRD is a **brief document** (2-5 pages), NOT a 50-page specification. Focus on "why" and "what", not "how".

### BRD Structure

```markdown
# [Project Name] — Business Requirements Document

## 1. Executive Summary
Brief description of the product, market, and goals.

## 2. Business Goals
Table with strategic goals, target values, and time horizons.

## 3. KPIs for MVP
Table: Metric | Target | Measurement method

## 4. Target Audience — User Personas
For each persona (2-4 total):
- Demographics (age, profession, income)
- Reading/usage habits
- Current solutions and pain points
- Motivation to switch
- Representative quote

## 5. MVP Scope
Two tables:
- "In MVP" — features included with justification
- "Not in MVP" — features excluded with reasoning and when they'll be added

## 6. Business Processes
Mermaid flowcharts for each core process (3-5 processes):
- Primary user journey (e.g., purchase flow)
- Admin/management flow
- Registration/authentication flow

## 7. Business Rules
Numbered table of rules (BR1, BR2, ...) covering:
- Pricing rules
- Access rules
- Content rules
- Payment rules

## 8. Non-Functional Requirements
Table covering:
- Performance (page load, API response time)
- Availability (uptime target)
- Security (authentication, encryption, data storage)
- Compatibility (browsers, devices)
- Localization
- SEO requirements

## 9. Constraints and Assumptions
Two tables:
- Constraints (budget, team, technology limitations)
- Assumptions (with risk if assumption is wrong)

## 10. Risks
Table: Risk | Probability | Impact | Mitigation

## 11. Dependencies
Table: Dependency | Type | Status

## 12. Glossary
Key terms and definitions
```

### Deliverables
- `docs/02-brd/business-requirements.md`

### Exit Criteria
BRD reviewed and approved by user.

---

## Phase 3: PRD — Product Requirements Document

### Goal
Detail functional requirements for development. The PRD translates business needs into implementable specifications.

### PRD Structure

```markdown
# [Project Name] — Product Requirements Document

## 1. Product Overview
Brief summary + high-level architecture diagram (Mermaid)

## 2. Feature Map
Mermaid mindmap showing all features grouped by area

## 3. User Stories
For EACH feature, use this format:

### US-XXX: [Title]
As [role], I want [action],
so that [value/outcome].

Priority: Must | Should | Could | Won't

Acceptance Criteria:
- Given [context], When [action], Then [result]
- (3-5 criteria per story)

UI Elements:
- Description of key UI components for this story

## 4. User Flows
Mermaid flowcharts for key user journeys:
- Primary purchase/usage flow
- Unauthenticated user flow
- Admin flow

## 5. Sitemap
Mermaid graph showing all pages and their relationships

## 6. MoSCoW Prioritization
Four tables:
- Must Have (MVP doesn't work without these)
- Should Have (adds value, but MVP works without)
- Could Have (nice to have if time permits)
- Won't Have (explicitly excluded from MVP)

## 7. Screen Specifications (Wireframes)
ASCII wireframes for key screens (4-6 screens):
- Use box-drawing characters
- Show layout, key elements, and interactions
- Include both desktop and mobile considerations

## 8. API Endpoints Overview
Tables grouped by domain:
- Method | Endpoint | Description | Auth Required
- Cover all CRUD operations

## 9. Validation Rules
Table of form validation rules:
- Field | Rules | Error messages

## 10. Error Handling
HTTP error codes table:
- Code | Meaning | When it occurs
```

### User Story Guidelines

- Write stories from the USER's perspective, not the developer's
- Each story must have **Acceptance Criteria** in Given/When/Then format
- Group stories by Epic (feature area)
- Number stories sequentially: US-001, US-002, etc.
- Include UI element descriptions for each story
- Aim for 12-20 stories for a typical MVP

### Wireframe Guidelines

- Use ASCII box-drawing characters (┌─┐│└─┘)
- Show header, content area, footer
- Include navigation elements
- Show key interactive elements (buttons, forms, cards)
- Annotate with element descriptions

### Deliverables
- `docs/03-prd/product-requirements.md`

### Exit Criteria
PRD reviewed and approved by user.

---

## Phase 4: Architecture & Technical Design

### Goal
Define technology stack, system architecture, database schema, and API design.

### Architecture Document Structure

```markdown
# [Project Name] — Architecture & Technical Design

## 1. Architecture Overview
- Architectural approach description
- Mermaid diagram showing layers and components
- Principles table (with "how we apply" column)

## 2. Technology Stack (Detailed)
Tables for each layer:
- Backend: Component | Technology | Version | Purpose
- Frontend: Component | Technology | Version | Purpose
- Infrastructure: Component | Technology | Purpose

## 3. Domain Model
If using DDD:
- Context Map (Mermaid diagram showing Bounded Contexts)
- For each Bounded Context:
  - Entities with properties and behavior methods (code)
  - Value Objects and Enums
  - Repository Interfaces
  - Domain Events

If not DDD:
- Data model with entity descriptions
- Relationships between entities

## 4. Database Schema
- ER Diagram (Mermaid erDiagram)
- Index specifications table
- Migration strategy

## 5. Application Layer Examples
- Show at least one complete feature slice (command/query + handler + validator + DTO)
- Demonstrate the pattern that will be repeated across all features

## 6. Solution/Project Structure
- Full directory tree with annotations
- Explain the purpose of each major directory
- Show both backend and frontend structure

## 7. API Design (Detailed)
- Authentication strategy (JWT, sessions, etc.)
- Response envelope format (JSON examples)
- Detailed endpoint documentation for each domain area
- Include request/response examples

## 8. Integration Flows
- Sequence diagrams for complex integrations (payments, email, etc.)
- External service configuration

## 9. Deployment & Infrastructure
- Docker Compose configuration (actual YAML)
- Production hosting options with cost comparison
- CI/CD pipeline description

## 10. Security
Table covering all security aspects:
- Authentication, authorization
- Data protection
- Input validation
- API security
```

### Architecture Decision Guidelines

- Always ask the user about their tech stack preferences FIRST
- Suggest modern, well-supported technologies
- Consider the budget constraints from BRD
- Start with simpler infrastructure (monolith) for MVP, plan for scaling later
- Use Docker from day one for reproducible environments

### Deliverables
- `docs/04-architecture/tech-design.md`

### Exit Criteria
Architecture reviewed and approved by user.

---

## Interaction Guidelines for the Agent

### General Rules

1. **Always ask before assuming** — Gather user input for business decisions
2. **Create documents incrementally** — Don't dump all 4 phases at once
3. **Use web search** — Research real market data, don't make up statistics
4. **Wait for approval** — Each phase needs user sign-off before proceeding
5. **Track progress** — Maintain a task tracker artifact
6. **Be concise in conversation** — Put details in documents, keep chat summaries short
7. **Use Mermaid diagrams** — For flows, ERDs, architecture, timelines
8. **Use tables** — For comparisons, feature lists, requirements

### Phase Transition Checklist

Before moving to the next phase:
- [ ] All deliverables for current phase are created
- [ ] User has reviewed the documents
- [ ] User has explicitly approved (said "ok", "approved", "good", etc.)
- [ ] Any open questions are resolved
- [ ] Task tracker is updated

### Document Quality Standards

- **Headers**: Use clear hierarchy (H1 > H2 > H3)
- **Metadata**: Every document starts with date, version, status, references
- **Cross-references**: Link between documents using file:// links
- **Diagrams**: Use Mermaid for all diagrams
- **Tables**: Use for structured data, comparisons, lists
- **Checklists**: Use for action items and requirements
- **Statuses**: Mark document status (Draft → Review → Approved)

### Directory Structure Convention

```
project-root/
└── docs/
    ├── 01-discovery/
    │   ├── competitive-analysis.md
    │   └── lean-canvas.md
    ├── 02-brd/
    │   └── business-requirements.md
    ├── 03-prd/
    │   └── product-requirements.md
    └── 04-architecture/
        └── tech-design.md
```

---

## Quick Start

When the user says something like "I have an idea for [product]. Help me plan it from scratch":

1. Acknowledge the idea enthusiastically
2. Explain the 4-phase process briefly
3. Ask the first set of questions (market, niche, format, team, budget, tech preferences)
4. Start Phase 1: Discovery with web research
5. Proceed through phases, getting approval at each step

**Total expected time**: 1-2 sessions for all 4 phases of documentation.
