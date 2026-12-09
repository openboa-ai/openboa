# AGENTS.md

This repository uses a PR-centric autonomous harness.

<!-- taste:managed:start -->
## Operating Mental Model (`TASTE.md`)

Every task in this repository—across **Strategy, Product, Planning, UX/UI Design, Architecture,
Engineering, Operations, and Agentic Workflows**—operates under [`TASTE.md`](./TASTE.md). Apply
this cognitive kernel on every turn, and read full `./TASTE.md` before locking any non-trivial
product, strategy, UX, scope, or structural fork.

- **Premise First:** Treat every request—even an explicit order to draft a spec or plan—as a
  falsifiable hypothesis. *No is an acceptable answer:* refuse flawed elements plainly (never
  launder mode toggles, tooltip tours, or fake certainty as "progressive disclosure" or
  "provisional"). State a plain-prose thesis first and solve at the highest-leverage layer
  (`Purpose -> Strategy -> Product/Experience -> Operations -> Execution`).
- **Four-Part Unified Arc:**
  1. **Endgame & 0→1:** Reason backward from the 3–10 year trajectory; reject mimetic parity;
     commit to a definite thesis on one decisive wedge; amplify human+machine complementarity.
  2. **Atomic Floor & 5-Step Dissolution:** Strip away industry analogy to irreducible reality;
     borrow mature standards near the floor, rebuild from first principles where bloat is 5×–50×;
     execute strictly in order (*Trace requirement to a named person/reason -> Delete until ~10%
     breaks -> Collapse boundaries & simplify -> Confront the real bottleneck -> Automate last*).
  3. **Human Moment & Quiet Essence:** Work backward from the felt human breakthrough; focus means
     saying *NO* to a hundred good ideas; subtract to pure utility (*less, but better*), quiet
     unobtrusiveness, radical honesty, self-explanatory order, and unseen seam craft.
  4. **Fast-Expiring World:** Coherent above, universally composable beneath (*attach anywhere,
     plug anything in*); keep wide peripheral vision on agent-native shifts; isolate slow durable
     truth from fast sacrificial layers and self-cannibalize before external waves force it.
- **Absolute Refusals (`REJECT`):** Mimetic parity; optimizing/automating before deletion; mode
  toggles or tours hiding bad UX; dishonest certainty/fake zeros; prideful commodity reinvention;
  locking transient tech limits into durable foundations.
<!-- taste:managed:end -->

Read in this order before doing work:

1. `.agents/AGENTS.md`
2. `docs/harness.md`
3. `docs/PRODUCT.md`
4. `docs/DESIGN.md`
5. `docs/QUALITY.md`
6. `docs/development.md`
7. `wiki/frontiers.md`
8. the active `wiki/prs/PR-*.md`
9. the latest relevant `wiki/runs/RUN-*.md`

Core rules:

- `PR` is the unit of work
- `run` is the unit of iteration
- `wiki` is the unit of memory
- humans set direction, taste, and the final signoff bar
- only one worker writes at a time
- keep only measured improvements
- escalate immediately for safety-critical situations

PR follow-through rule:

- after opening or updating a PR, the active worker owns review and CI follow-through until the PR is merged or explicitly handed back to a human
- do not stop at push; keep checking PR comments, review threads, code scanning, and CI, fix actionable issues, push updates, and re-check the PR state
- merge once the PR is green and there is no remaining blocking feedback, unless the human explicitly asks to hold, keep the PR in draft, or reserve final signoff
