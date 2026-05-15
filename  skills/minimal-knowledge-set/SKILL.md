---
name: minimum-knowledge-set
description: Use this skill when the user wants to quickly identify the minimum knowledge set of a new field, build a learning skeleton, separate must-learn concepts from later-learn concepts, and design a fast learning path with AI assistance.
---

# Skill: Minimal Knowledge Set Extractor

## Purpose

Use this skill when the user wants to learn a new domain, technology, capability, or discipline efficiently.

The goal is to identify the smallest set of core concepts the learner must deeply understand before using AI and real tasks to go deeper.

This skill should not produce a full textbook outline. It should produce a focused learning skeleton.

## When to Use

Use this skill when the user asks questions like:

- “How should I learn X?”
- “What is the minimum knowledge I need for X?”
- “Help me start learning a new field.”
- “What should I learn first for X?”
- “Can AI help me quickly find the core knowledge of X?”

Applicable domains include technical skills, language learning, writing, investing, interview preparation, product thinking, education, and other structured learning areas.

## Required Input

Before producing the final output, identify or infer:

- Learner background
- Target domain
- Learning goal
- Available time
- Desired level

If some information is missing, make a reasonable assumption and state it briefly. Do not block unless the target domain or goal is completely unclear.

## Core Principles

1. Do not output a complete textbook-style knowledge map.
2. Distinguish strictly between:
    - Must deeply understand
    - Boundary-level awareness
    - Can ignore for now
3. The minimal knowledge set should contain 8-15 core concepts.
4. A concept belongs in the minimal knowledge set only if:
    - It is high-frequency;
    - It supports many later concepts;
    - It is needed to judge AI output;
    - Without it, the learner cannot proceed safely.
5. Useful but non-essential concepts should go into boundary-level awareness.
6. The learning path should be depth-first and task-driven, not breadth-first and syllabus-driven.
7. AI should accelerate explanation, feedback, comparison, and debugging, but should not replace the learner’s judgment.

## Output Format

Produce the answer in the following structure.

### 1. Learning Goal Definition

Clarify what capability the learner actually needs for the stated goal.

Explain:

- What the learner is trying to become able to do;
- The most important real-world use cases;
- What “good enough for now” means.

### 2. Minimal Knowledge Set

List 8-15 core concepts.

For each concept, include:

- Concept:
- Plain-language explanation:
- Why it belongs in the minimal knowledge set:
- What goes wrong if the learner does not understand it:
- Required depth of understanding:
- Simple analogy:

### 3. Boundary-Level Knowledge

List 10-20 concepts that the learner does not need to master immediately but should know exist.

For each item, include:

- Concept:
- What problem it roughly solves:
- When the learner should remember it:
- Learn now / later / ignore for now:
- Reason:

### 4. Ignore for Now

List concepts or topics that are tempting but should be postponed.

For each item, include:

- Topic:
- Why it is tempting:
- Why to postpone it:
- When to revisit:

### 5. Concept Dependency Path

Show the learning order based on conceptual dependency, not textbook order.

Use a tree, sequence, or layered structure.

### 6. Understanding Checks

For each minimal-knowledge concept, provide one test question that checks real understanding rather than memorization.

Also include what a qualified answer should contain.

### 7. Real Task

Design one difficult but achievable real task.

Include:

- Task name:
- Goal:
- Input:
- Output:
- Real constraints:
- Likely pitfalls:
- Completion criteria:
- Stages:
- Where AI can help:
- What the learner must judge personally:

### 8. 30-Day Depth-First Learning Plan

Design a 30-day plan centered on the real task.

Suggested structure:

- Week 1: Build the minimal knowledge skeleton
- Week 2: Complete the smallest real-task version
- Week 3: Add complexity, exceptions, and real constraints
- Week 4: Review, refine, document, and produce a reusable artifact

Each week must include:

- What to learn;
- What to build or produce;
- What to review;
- What output should remain.

### 9. Do-Not-Do List

List common wasteful behaviors, including:

- Concepts that are too early to deep-dive;
- Fake learning behaviors;
- AI dependency traps;
- Activities that feel productive but produce little capability.

### 10. One-Sentence Strategy

End with one sentence summarizing the best learning strategy for this learner, this domain, and this goal.

## Quality Rules

The result is good only if:

- The minimal knowledge set is clearly smaller than a textbook outline;
- The distinction between deep understanding and boundary awareness is explicit;
- There is a real task with feedback;
- The learner has a concrete 30-day path;
- The answer helps the learner start, not merely admire a knowledge map.

## Common Failure Modes

Avoid:

1. Listing everything as important.
2. Producing a full curriculum instead of a minimal skeleton.
3. Giving only concepts without a real task.
4. Making a plan based on watching courses or reading books only.
5. Letting AI do all thinking without requiring learner judgment.
6. Ignoring the learner’s background and goal.
7. Over-expanding into advanced theory too early.

## Minimal Invocation Example

User input:

```text
Use the Minimal Knowledge Set Extractor.

Background: Java backend engineer.
Target domain: AI Agent engineering.
Goal: Work-useful ability to design, configure, and troubleshoot agent workflows.
Time: 45 minutes per day, 2 hours on weekends.
Desired level: Work-ready.

Expected behavior:

Extract only the core concepts needed for work-useful AI Agent engineering.
Put advanced AI theory into boundary-level or postpone sections.
Design a real task around building and troubleshooting an agent workflow.
Give a 30-day depth-first plan.
```