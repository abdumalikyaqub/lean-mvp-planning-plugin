# Lean MVP Planning Plugin

This is a custom plugin and skill designed for AI coding agents to help you plan software projects from scratch, following **Lean Startup**, **Agile**, and **Scrum** principles.

## What it does

Instead of jumping straight into coding, this skill forces the AI agent to take a systematic approach to product discovery and documentation. It guides you through 4 distinct phases before a single line of code is written:

1. **Discovery & Research**: Market research, defining the target audience, and creating a one-page **Lean Canvas** instead of a bloated business plan.
2. **BRD (Business Requirements Document)**: Capturing high-level business goals, user personas, MVP scope, and business rules.
3. **PRD (Product Requirements Document)**: Detailing functional requirements via User Stories (with Given/When/Then acceptance criteria), User Flows (Mermaid diagrams), and Wireframes.
4. **Architecture & Technical Design**: Defining the tech stack, Domain Model (DDD), Database Schema (ER diagram), API Design, and DevOps setup.

## How to use it

1. Install this plugin in your AI agent's environment.
2. Start a new conversation and say something like: 
   > *"I have an idea for an online bookstore. Help me plan it from scratch using your Lean MVP Planning skill."*
3. The agent will acknowledge the skill and start asking you business questions (target market, budget, team size).
4. Follow the agent's lead. It will create artifacts step-by-step and ask for your approval before moving to the next phase.

## Directory Structure

When the AI runs this skill, it will automatically generate documentation in the following structure:

```text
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

## Why use this?

AI agents are great at writing code, but they often struggle with product context. By running this skill first, you provide the AI with deep, structured context about *why* the product exists, *who* it's for, and *how* it should work. This drastically improves the quality of the code the AI will generate in the subsequent development phases.
