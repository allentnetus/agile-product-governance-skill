---
name: agile-product-governance
description: Use when designing, assessing, or improving agile product and R&D governance, delivery operating models, multi-team collaboration, platform governance, product transformations, technical-debt governance, or quality and release controls, especially when project types, risks, and constraints differ.
---

# Agile Product Governance

## Overview

Design a governance model that fits the work. Keep value, evidence, quality, flow, and learning consistent; tailor rituals and controls to uncertainty, reversibility, risk, dependency, and change cost.

If the workspace contains `20_Knowledge/产品与组织治理/平台级敏捷产品研发治理框架.md`, read it before producing a proposal. Read [references/operating-model-template.md](references/operating-model-template.md) for the required output shape.

## Assess before prescribing

Collect or state assumptions for: outcome and users, uncertainty and available evidence, reversibility and regulatory risk, delivery shape, dependency/change cost, team stability, and data/operational readiness.

| Observable condition | Default operating mode |
|---|---|
| Continuous support or frequently changing work | Kanban with explicit workflow, WIP controls, and SLE |
| Short-cycle usable increments with a stable team | Scrum or short iterations with a Product Goal and iteration goal |
| High-risk, regulated, irreversible, or migration work | Hybrid: iterative learning plus risk gates, evidence, approval, and rollback |
| Stable, repeatable operations | Standard work, automation, and service-level management |

Do not prescribe a fixed committee, meeting cadence, capacity split, or tool without evidence that it fits the context.

## Produce the governance proposal

1. State the recommended mode and the reason; name what is explicitly out of scope.
2. Define the five loops: value, discovery, flow, quality/risk, and learning/organization.
3. Map product goal to investment theme, near-term objective, usable increment, and outcome evidence; assign decision rights.
4. Specify flow policies: work-item boundaries, start/finish points, WIP, pull/expedite rules, dependencies, and SLE where work is continuous.
5. Define risk-tiered DoD, release/rollback conditions, and the minimum security, privacy, accessibility, performance, observability, and operational checks appropriate to the risk.
6. Pair outcome measures with flow, delivery-health, and quality measures. State that measures diagnose systems and do not rank individuals.
7. List limitations, anti-patterns, and a 30/90-day adoption sequence.

## Guardrails

- Do not treat Agile, Scrum, and Kanban as synonyms. If using only selected Scrum elements, call it a hybrid model.
- Do not use experiments or rapid release as substitutes for approval, audit, or professional risk control in irreversible or high-risk work.
- Do not call a release successful without usable-increment and outcome evidence.
- Do not use story points, deployment frequency, or cycle time as individual performance targets.
- Do not apply one workflow across discovery, delivery, migration, and operations without an explicit tailoring decision.

## Common mistakes

| Mistake | Corrective action |
|---|---|
| Ceremony-first transformation | Start with goals, decision rights, and evidence loops |
| Task board presented as Kanban | Add workflow definition, WIP control, policies, and SLE |
| Technical debt described only as code quality | Link it to risk, delivery friction, user impact, or lost opportunity |
| One-size-fits-all governance | Separate universal principles from context-specific practices |
