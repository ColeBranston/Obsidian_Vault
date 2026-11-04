**Scrumban** is a **hybrid**: [[Scrum]]'s rhythm and learning plus [[Kanban]]'s flow. Introduced by Corey Ladas (*Scrumban*, 2009) as a path for Scrum teams moving toward Kanban — many teams found the hybrid was what they needed and stayed. Popular with teams mixing planned product work and unplanned requests (maintenance, platform teams).

| Keeps from Scrum | Adds from Kanban |
|---|---|
| A prioritized backlog | A board with WIP limits |
| Regular planning and reviews | Pulling work, not assigning it |
| Retrospectives | Flow metrics like cycle time |
| A cross-functional team | Planning on demand |

**How it works**
- **Planning on demand** — plan when the Ready queue drops below a set level (triggered by the board, not the calendar).
- **WIP limits** — cap each stage instead of committing a sprint's worth.
- **Pull, don't assign** — people take the top Ready item when they have capacity.
- **Optional iterations** — keep a review/retro cadence (often 2 weeks) even with continuous flow.
- **Freeze and triage** — near a deadline, stop starting new work and cut low-value items.
- **Flexible roles** — keep the ones that help, such as a [[Product Owner]].

*Moving from Scrum to Scrumban, one step at a time (slide 17)*

```mermaid
flowchart LR
    s1["1. Map your real workflow<br>split In progress into actual stages"] --> s2["2. Add WIP limits<br>start near team size, tighten"]
    s2 --> s3["3. Switch to pull<br>finish and unblock first"]
    s3 --> s4["4. Plan on demand<br>refill Ready at threshold"]
    s4 --> s5["5. Measure, then decide<br>track cycle time; keep or drop the sprint boundary"]
```
