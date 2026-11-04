**Planning poker** is a team technique for estimating [[Story Points|story points]] without anchoring on one person's guess. Each member has their own deck of cards: **1 · 2 · 3 · 5 · 8 · 13 · 20 · 40 · 100**.

*The planning poker loop (slide 24)*

```mermaid
flowchart TD
    a["Discuss one issue at a time"] --> b["Each member secretly picks a card"]
    b --> c["On the count of 3, everyone reveals at once"]
    c --> d{"Numbers match or very close?"}
    d -- Yes --> e(["Take that estimate"])
    d -- No --> f{"Already re-voted?"}
    f -- No --> g["Lowest and highest voters explain their reasoning"]
    g --> b
    f -- "Yes, still varies" --> h(["Take the majority's number"])
```

Hiding the card until the reveal avoids bias and influence between team members.

> [!warning] Diagram check
> The slide says to "repeat steps 4–6" and, if numbers *still* vary, take the majority — drawn here as one re-vote before falling back. Check the exact number of rounds with your instructor.
