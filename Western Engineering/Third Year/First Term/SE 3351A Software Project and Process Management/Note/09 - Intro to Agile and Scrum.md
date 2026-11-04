---
source: 09-IntroToAgileAndScrum.pptx
tags: [SE3351A, ProjectManagement, Agile]
---

# Intro to Agile Project Management for Software Engineering

> [!info]- Slide index — where each section comes from
> | Section of this note | Slides in the deck |
> |---|---|
> | **Where Project Type Matters** | 2 Where would the type of the project differ? · 3 *(answer: the execution)* |
> | ⤷ SE execution activities | 4 Activities needed for executing SE projects? · 5 *(the five activities)* · 6 How can these activities be managed |
> | **Managing SE Activities** | |
> | ⤷ `Waterfall Model` | 7 The classical waterfall 📊 · 8 Waterfall models *(advantages / disadvantages)* |
> | ⤷ `Iterative Model` | 9 Iterative Models · 10 *(Waterfall vs Iterative table)* |
> | ⤷ Agile Methodology | 11 The Agile Methodology · 12 *(Iterative vs Agile table)* |
> | ⤷ `Agile Manifesto` | 13 The Agile Manifesto · 14 *(four value pairs)* · 15 12 Principles of the Agile methodology |
> | ⤷ `Agile Framework` | 16 Agile Framework |
> | **Scrum Framework** | 17 *part divider: Scrum Framework* |
> | ⤷ `Scrum` | 18 Scrum Framework · 19–23 Scrum as a Management Framework 📊 · 24 Scrum Pillars and Values · 25 The Scrum Framework · 32 *(3 roles / 3 artifacts / 5 events)* 📊 |
> | ⤷ `Product Backlog` | 26 *(prioritized collection of requirements)* |
> | ⤷ `Sprint Backlog` | 27 *(subset for current sprint)* · 28 *(broken into tasks)* |
> | ⤷ `Shippable Product Increment` | 29 *(outcome of each sprint)* |
> | ⤷ `Sprint` | 30 *(successive, equal-length work cycles)* |
> | ⤷ `Daily Scrum` | 31 *(15-minute stand-up)* |
> | ⤷ `Product Owner` | 33 *(owns vision, focus on the product)* |
> | ⤷ `Scrum Master` | 34 *(coaches, removes impediments)* |
> | ⤷ `Development Team` | 35 *(delivery team)* |

## Where Project Type Matters

> [!question] Which focus area would differ based on the project's discipline?
> **Execution.** Initiating, planning, monitoring and closing look much the same for any project; *how the work gets done* depends on the field.

For software engineering, executing the project means carrying out these activities:

| Activity | What it does |
|---|---|
| Requirements analysis & specification | Gather and document all user needs into a formal spec (SRS) |
| System & object design | Turn requirements into hardware/software architecture and low-level design |
| Implementation & unit testing | Turn the design into source code and test each component |
| Integration & system testing | Merge all modules and test the complete system for defects |
| Maintenance | Deploy the software and provide ongoing fixes and updates |

**So how should these activities be managed?**

## Managing SE Activities

![[Waterfall Model]]

*The classical waterfall, with a feedback arrow back to the previous stage (slide 7)*

```mermaid
flowchart TD
    ra["Requirements analysis"] -- "Requirements definition" --> spec["Specification"]
    spec -- "Req. spec / Functional spec / System spec" --> des["Design"]
    des -- "Design spec: system design, module design" --> code["Coding"]
    code -- "... and unit testing" --> test["Testing"]
    test -- "Integration and system testing" --> impl["Implementation<br>(installation and acceptance)"]
    impl -.-> test
    test -.-> code
    code -.-> des
    des -.-> spec
    spec -.-> ra
```

The slide's text describes it as a linear, step-by-step model where each stage (feasibility study, requirements analysis, design, coding, testing, maintenance) must fully finish before the next, leaving little room to revisit earlier steps.

| Advantages | Disadvantages |
|---|---|
| **Simple** — linear structure with specific deliverables and a review per phase | **Inflexible** — changing requirements after a phase is closed is hard and expensive |
| **Clear milestones** — entry/exit criteria make progress easy to track | **High risk** — major defects often surface only at integration or testing |
| **Well documented** — clear blueprint; easy onboarding | **No working software until late** — client sees nothing functional until the end |
| **Ideal for stable projects** with well-defined, unchanging requirements | **Poor fit** for complex, long-term, object-oriented or high-risk projects |

> [!warning] Diagram check
> The edge labels are each stage's output as printed beside the boxes; the small curved arrows on the slide are drawn as dashed feedback to the previous stage. Check against slide 7.

![[Iterative Model]]

### Agile Methodology

**Agile** takes the core idea of iterative development and adds **extreme adaptability** and a **people-first mindset**.

| | Standard iterative model | Agile methodology |
|---|---|---|
| Primary focus | **The process** — repeated cycles building out a predetermined architectural scope | **The value** — immediate user value, adapting to what users actually need |
| Cycle length | **Variable** — can span months, large subsystem blocks | **Ultra-short** — 1–4 week sprints with working software |
| Team structure | **Traditional** — siloed devs, testers, BAs passing work along | **Cross-functional** — small self-organizing teams working together daily |
| Feedback loop | **Periodic** — at major milestones | **Continuous** — daily stand-ups, sprint reviews and retrospectives |
| Documentation | **Structured** — formal specs before each iteration | **Minimal / dynamic** — working software over comprehensive docs |

![[Agile Manifesto]]

![[Agile Framework]]

## Scrum Framework

![[Scrum]]

![[Product Backlog]]

![[Sprint Backlog]]

![[Shippable Product Increment]]

![[Sprint]]

![[Daily Scrum]]

![[Product Owner]]

![[Scrum Master]]

![[Development Team]]
