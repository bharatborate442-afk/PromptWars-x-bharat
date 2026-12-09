TRIAD AI 5.0

Multi-Agent Event Planning & Decision Intelligence System

A transparent, multi-agent decision-support system that transforms event requirements into structured, budget-aware, risk-assessed execution plans.

Live Demo →

⸻

Problem Statement

Planning an event requires coordinating multiple tasks, dependencies, budgets, timelines, and potential risks. These decisions are often fragmented, making it difficult to identify bottlenecks and evaluate feasibility.

TRIAD AI addresses this challenge through a coordinated multi-agent architecture that generates, evaluates, and explains event plans.

Our Solution

TRIAD AI uses four coordinated intelligence roles:

Agent	Responsibility
Mastermind	Creates tasks, dependencies, and execution plans
Workhorse	Allocates budgets and optimises resources
Devil’s Advocate	Identifies risks, bottlenecks, and failure scenarios
Orchestrator	Evaluates agent outputs and coordinates final decisions

Each agent contributes a specialised analysis to the overall planning process.

Key Features

* Automated event plan generation
* Dependency-aware task scheduling
* Directed Acyclic Graph (DAG) validation
* Dynamic critical path calculation
* Task slack and schedule feasibility analysis
* Budget allocation and contingency reserve
* Risk scoring and prioritisation
* Agent reasoning and evidence reports
* Orchestrator recommendations
* Audit trail and decision history
* JSON plan export
* Automated quality assurance suite

Technical Architecture

TRIAD AI uses a modular JavaScript architecture.

Planning Engine

* Generates structured event tasks.
* Validates dependencies.
* Detects circular dependencies.
* Calculates execution order.

Scheduling Engine

* Uses graph-based forward and backward passes.
* Calculates critical path and task slack.
* Independently verifies the longest path.

Resource Engine

* Allocates operating budgets.
* Maintains contingency reserves.
* Checks allocation consistency.

Risk Engine

* Evaluates probability and impact.
* Calculates risk scores.
* Generates mitigation recommendations.

Quality Assurance

* Validates inputs and edge cases.
* Tests graph integrity.
* Checks budget and schedule calculations.
* Verifies JSON export integrity.

Testing & Validation

TRIAD AI 5.0 includes 34 automated validation checks covering:

* Input validation
* Task generation
* Dependency integrity
* Cycle detection
* Topological ordering
* Critical path verification
* Budget balancing
* Contingency reserve
* Risk scoring
* Schedule feasibility
* Agent explainability
* Invalid input handling
* JSON serialisation

Latest local test result: 34/34 passed.

Security & Reliability

* Input validation and sanitisation
* Safe DOM rendering
* Controlled numeric boundaries
* Dependency graph validation
* Safer JSON export handling
* Error handling for invalid inputs

Technology Stack

* HTML5
* CSS3
* Vanilla JavaScript
* Graph-based scheduling algorithms
* JSON data handling
* GitHub Pages deployment

No external runtime framework is required.

Getting Started

1. Clone or download this repository.
2. Open index.html in a modern browser.
3. Enter event details.
4. Initialise the planning engine.
5. Review agent reports, tasks, budget, risks, and schedule.
6. Run the automated tests.
7. Export the generated plan as JSON.

Project Structure

TRIAD-AI/
├── index.html
├── style.css
├── script.js
└── README.md

Important Technical Note

TRIAD AI 5.0 currently implements a deterministic, rule-based multi-agent simulation. Its specialised agents operate through coordinated JavaScript logic rather than independent external LLM API calls.

This design provides reproducible decisions, transparent reasoning, and locally executable functionality.

Future Scope

* Integration with live LLM APIs
* Dynamic vendor and venue recommendations
* Real-time event monitoring
* Collaborative multi-user planning
* Predictive cost and risk modelling
* Calendar and task-management integrations

Live Application

Launch TRIAD AI 5.0

⸻

TRIAD AI 5.0 — Plan Smarter. Allocate Better. Anticipate Risk.
