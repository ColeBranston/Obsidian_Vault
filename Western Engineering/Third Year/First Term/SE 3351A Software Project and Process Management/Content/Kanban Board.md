A **Kanban board** shows the team's **real workflow** stages as columns, left to right, with a **WIP limit** on each in-progress column.

*Anatomy of a Kanban board (slide 10)*

```mermaid
flowchart LR
    subgraph backlog["Backlog · no limit"]
        b1["Reports"]
        b2["Export"]
        b3["Alerts"]
    end
    subgraph ready["Ready · WIP 4"]
        r1["Search"]
        r2["Filters"]
    end
    subgraph dev["Develop · WIP 3"]
        d1["Login"]
        d2["Blocked"]
        d3["Profile"]
    end
    subgraph test["Test · WIP 2"]
        t1["Upload"]
    end
    subgraph done["Done · delivered"]
        x1["Signup"]
        x2["Billing"]
    end
    backlog -- "commitment point" --> ready
    ready --> dev
    dev --> test
    test --> done
    classDef blocked stroke:#c0392b,stroke-width:2px
    class d2 blocked
```

- **WIP limits** — a full column means *finish before you pull*. With Develop at 3/3, nobody starts something new; they help unblock or test instead.
- **Commitment point** — moving an item into Ready means *"we will do this"*; cycle time starts here.
- **Blockers** — flagged visually so they get attention first.

Common extras: an **expedite lane** for urgent items, and splitting columns into *doing* / *done* to show work waiting for the next stage.
