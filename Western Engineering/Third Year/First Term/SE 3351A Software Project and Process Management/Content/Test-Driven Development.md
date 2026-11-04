**Test-driven development (TDD)** is the most widely adopted [[Extreme Programming|XP]] practice: a tiny cycle repeated every few minutes.

*Red → Green → Refactor (slide 22)*

```mermaid
flowchart LR
    red["1 · Red<br>Write a failing test"] --> green["2 · Green<br>Make it pass"]
    green --> ref["3 · Refactor<br>Clean up the design"]
    ref -- "repeat every few minutes" --> red
```

- **Red** — describe one small behaviour; run it and watch it fail (proves the test actually tests something).
- **Green** — write the simplest code that passes — nothing more (stops over-engineering).
- **Refactor** — remove duplication and improve names while every test stays green.

Over time the tests become living documentation and a **safety net** that makes change cheap.
