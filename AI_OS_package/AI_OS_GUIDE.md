
# AI OS GUIDE

## What is AI OS?
AI OS is a structured set of markdown documents that guide AI to behave like an architect, not just a code generator.

Workflow:
Idea → Architecture Decision → Spec → Tasks → Implementation → Review

---

# Folder Meaning

## 00_CORE
Defines philosophy and workflow.

- PHILOSOPHY.md — mindset of spec-first engineering
- WORKFLOW.md — development stages
- AI_SELF_REVIEW.md — checklist before finishing work

## 01_PRODUCT
Templates for feature planning.

- FEATURE_SPEC_TEMPLATE.md — spec format
- TASK_PLAN_TEMPLATE.md — task breakdown

## 02_ARCHITECTURE
Architecture decision system.

- ARCHITECTURE_DECISION_MODE.md — forces multiple options
- TRADEOFF_ANALYSIS_TEMPLATE.md — comparison matrix

## 03_SECURITY
Security standards.

## 04_DATABASE
Database design rules.

## 05_PERFORMANCE
Performance optimization.

## 06_OBSERVABILITY
Monitoring, logs, metrics.

## 07_SCALABILITY
Scaling strategy.

## 08_DEPLOYMENT
CI/CD and production deployment.

---

# AI Workflow

Example prompt:
Build register and login feature

AI should:

1. Propose architecture options
2. Analyze tradeoffs
3. Recommend architecture
4. Write feature spec
5. Create task plan
6. Implement feature
7. Run self review

---

# Example Prompt

New feature: Register and Login

Stack:
FastAPI + PostgreSQL + Redis

Constraints:
Team size: 2
Expected users: 50k

Use AI OS.

Tasks:
1. Propose architecture options
2. Do tradeoff analysis
3. Generate feature spec
4. Create task plan
5. Implement feature
6. Run self review
