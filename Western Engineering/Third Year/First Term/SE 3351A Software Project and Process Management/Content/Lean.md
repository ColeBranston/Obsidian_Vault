**Lean** is a **mindset**: maximize customer value by removing waste from the whole system. The customer defines value; everything that doesn't add it is waste.

*From the factory floor to software (slide 4)*

```mermaid
timeline
    1950s–70s : Toyota Production System : Taiichi Ohno builds just-in-time flow
    1990 : "Lean" goes global : The Machine That Changed the World popularizes the term
    2003 : Lean Software Development : Mary and Tom Poppendieck adapt it to software
    2011 : The Lean Startup : Eric Ries applies it to new products and experiments
```

Lean has **no ceremonies of its own**, but brings a well-tested toolbox:

| Tool | What it does |
|---|---|
| **Value stream mapping** | Map every step from idea to customer and find where work sits waiting |
| **Pull systems** | Start new work only when capacity frees up — stops overload ([[Kanban]] implements this directly) |
| **Kaizen** | Small, continuous improvements by everyone (a [[Sprint Retrospective]] is kaizen) |
| **Stop the line** | Fix problems at the source the moment they appear (Toyota's andon cord ≈ fix a broken build now) |
| **Five whys** | Keep asking *why?* until you hit the root cause |
| **Build–measure–learn** | Test ideas with small experiments before scaling them (Lean Startup) |

What counts as waste: [[Seven Wastes of Software]].
