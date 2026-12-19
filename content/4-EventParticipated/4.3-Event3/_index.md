---
title: "From Coding Agents towards the Software Factory"
date: 2026-12-19
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

### 1. General Information

* **Event Name:** From Coding Agents towards the Software Factory
* **Date:** Saturday, 19/12/2026
* **Location:** AWS Office, Ho Chi Minh City
* **Role:** Attendee

---

### 2. Key Takeaways

#### 1. From Human Teams to AI Coding Agents & the New Bottleneck
The workshop opened by tracing how software engineering evolved across three eras: before 2001 with large Waterfall teams (bottleneck: Infrastructure), 2001–2022 with Cloud, Agile, and DevOps (bottleneck: People), and 2023–now with AI Agents. Today, the primary bottleneck has shifted to **Trust + Governance**, because AI produces code far faster than engineering teams can review and verify it.

Speakers also mapped the four overlapping stages of AI adoption in development: **Code Completion** (autocomplete), **Code Generation** (assistant), **Agentic Coding** (iterative tool execution), and **Autonomous Software Engineering** (multi-step outcomes with increasing autonomy).

#### 2. Five Tensions: Speed vs. Quality & Autonomy vs. Control
A major discussion centered on the trade-offs of AI-led development. While AI can ship code much faster in week one, unreviewed output accumulates technical debt that degrades codebase quality and slows teams down within months.

We also examined the **Autonomy vs. Control** spectrum—from *AI suggests, you write* to *AI runs alone*—through a practical 3:00 AM scenario where an AI agent ships a security-sensitive change with passing tests but no human review. This highlighted the need to define clear approval boundaries for critical code paths.

#### 3. Software Factory Concepts & The Knowledge Hub
When running a coding agent locally, the human engineer still owns everything except typing: choosing the task, watching the agent work, reading the diff, and merging. Because **your attention is the limit**, teams must standardize context rather than relying on ad-hoc prompts.

In the final session, we learned the **Knowledge Hub** pattern: maintaining one shared Git repository containing agent rules, ADRs, coding standards, test cases, and runbooks. Engineers sync the hub every morning, let agents read it before writing code, and write every new decision back to the hub—reinforcing that *code is produced by agents, while knowledge is engineered by people*.

---

### 3. Attendance Photo

![From Coding Agents towards the Software Factory Attendance](/images/4-EventParticipated/4.3-Event3/event3_checkin.jpg)

---

### 4. Lessons Learned

* AI accelerates implementation, but human engineers remain accountable for defining test invariants, reviewing diffs carefully, and owning system architecture.
* Organizing clear project documentation, standards, and ADRs in a shared Knowledge Hub directly improves both human teamwork and AI-assisted output quality.
