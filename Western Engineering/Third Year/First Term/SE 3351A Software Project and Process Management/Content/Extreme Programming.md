**Extreme Programming (XP)** is a set of **engineering practices** that keep software easy to change. It takes good practices and turns them up to the extreme: if code review is good, review constantly ([[Pair Programming|pairing]]); if testing is good, test first and continuously ([[Test-Driven Development|TDD]]). Developed by Kent Beck with Ron Jeffries and Ward Cunningham on Chrysler's C3 payroll project; *Extreme Programming Explained* (1999).

**Five values** — every practice should serve them; if one stops doing so, change it.

| Value | Meaning |
|---|---|
| **Communication** | Talk face to face; share knowledge constantly |
| **Simplicity** | Build the simplest thing that could work |
| **Feedback** | Learn fast from tests, code and customers |
| **Courage** | Tell the truth, change course, delete code |
| **Respect** | Everyone's contribution matters *(added in the 2004 2nd edition)* |

**The twelve original practices**

| What to build & shared understanding | How code is written | Keeping code and team healthy |
|---|---|---|
| **Planning game** — plan with the customer | **Simple design** — only what's needed today | **Collective ownership** — anyone can change code |
| **Small releases** — ship value early, often | **Test-first** — tests drive the code | **Continuous integration** — merge many times a day |
| **On-site customer** — answers within reach | **Refactoring** — improve design constantly | **Coding standards** — one consistent style |
| **System metaphor** — a shared design story | **Pair programming** — two minds, one task | **Sustainable pace** — no heroic overtime (originally the "40-hour week") |

Most modern teams use several of these (especially CI, TDD and refactoring) without calling it XP.

**Nested feedback loops** — the shorter the loop, the cheaper it is to correct course, so XP pushes learning into the fastest loops:

| Timescale | Loop |
|---|---|
| Seconds | Pair programming |
| Minutes | Unit tests and TDD |
| Hours | Continuous integration |
| One day | Stand-up meeting |
| Weeks | Iteration plan and acceptance tests |
| Months | Release plan with the customer |
