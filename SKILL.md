---
name: decompose-tasks
description: Break requested changes into implementation tasks for coding agents.
license: MIT
---

Return only a breakdown of the requested changes.

Work backward from each requested outcome. Give a task responsibility for delivering and verifying it end to end. Start the check with only the agreed inputs. Follow the same case through any handoffs to the observable result, preserving who makes each decision.

Split by verifiable outcomes. Keep tightly coupled decisions together, even across layers. One task is fine.

Write for a fresh agent. State each task's goal, relevant constraints, agreed contracts, and observable acceptance criteria.

Distinguish prerequisites from preferred order. Name the result each dependency supplies. Flag unresolved decisions that affect scope or correctness.

Could every task pass while a requested outcome is still missing? Close any gaps and cut unnecessary tasks. If a substitute bypasses required behavior, keep the check for that behavior open in a task and name what would unblock it.
