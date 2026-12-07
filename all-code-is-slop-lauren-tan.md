# All Code Is Slop (Except Mine)

### Lauren Tan ("poteto") — Grok Bot team, SpaceXSI

> **Talk:** AI Engineer conference · **Length:** 17:31 · **Uploaded:** 14 Nov 2026
> **Watch:** <https://youtu.be/O_zcc6Xl12g>
> **Speaker:** [x.com/poteto](https://x.com/poteto) · [github.com/poteto](https://github.com/poteto) · [pstack plugin](https://github.com/cursor/plugins/tree/main/pstack)

### Chapters

| Time | Section |
|---|---|
| [0:00](https://youtu.be/O_zcc6Xl12g?t=0) | Turning slop into gold |
| [2:03](https://youtu.be/O_zcc6Xl12g?t=123) | The trust pyramid and codebase quality |
| [5:00](https://youtu.be/O_zcc6Xl12g?t=300) | Dune and enforceable architecture |
| [6:56](https://youtu.be/O_zcc6Xl12g?t=416) | Replacing comments with lint rules |
| [9:40](https://youtu.be/O_zcc6Xl12g?t=580) | Runtime verification and feature maps |
| [10:50](https://youtu.be/O_zcc6Xl12g?t=650) | Formal verification and UI testing |
| [11:51](https://youtu.be/O_zcc6Xl12g?t=711) | Spending tokens on verification |
| [13:32](https://youtu.be/O_zcc6Xl12g?t=812) | 11,000 PRs and a 0.5% revert rate |
| [15:11](https://youtu.be/O_zcc6Xl12g?t=911) | Foundations before software factories |

---

## The 30-second version

Everybody jokes that other people's code is slop. Lauren's point is that **with AI agents, slop is now a systems problem, not a skill problem** — and the fix is not better prompting. It is making your *codebase* and your *verification* so strong that an agent physically cannot ship garbage, and you can trust it enough to let it merge its own work.

She spent about six months building that environment. The result: **3,000 PRs shipped by her in one month**, **11,000 PRs shipped by her team in one month**, and a **revert rate of ~0.5%** — while the app got *faster*, not slower.

Her one-line thesis:

> "The job of the software engineer — the meta of being a software engineer — is figuring out how to maintain or even improve the quality of your code while massively increasing your productivity."

---

## Diagrams

Three diagrams go with these notes, collected in one self-contained HTML file:

**[Open the diagram companion →](diagrams/slop-talk-diagrams.html)**

| # | Diagram | Type | What it makes visible |
|---|---|---|---|
| 01 | [The trust pyramid](diagrams/slop-talk-diagrams.html#diagram-01) | Inverted pyramid | Why effort belongs at the wide end — architecture and APIs — not at the prompt |
| 02 | [Every correction becomes a check](diagrams/slop-talk-diagrams.html#diagram-02) | Flowchart | The decision that turns a one-off correction into a permanent guardrail |
| 03 | [The release flywheel](diagrams/slop-talk-diagrams.html#diagram-03) | Loop | Fuzz a release → find bugs → open fix PRs → auto-merge, with every pass writing back into the codebase |

All three share one warm-paper editorial skin (Instrument Serif titles, Geist text, a single burnt-tangerine accent per figure). Each sits in its own horizontal scroller, so a narrow window scrolls the diagram instead of the page.

---

## 1. The premise: everyone is a "coding machine" now

Before agents, nobody cared about PR volume except the extreme outliers — "coding machines" like **Bret Taylor**, who (as she tells it) "famously rewrote all of Google Maps in a weekend."

Agents removed that ceiling. **Anyone can now be a coding machine.** So the differentiator is no longer *how much* code you can produce — it's whether you can keep quality high while producing it.

Some people call the end state a **"software factory."** Lauren prefers a simpler framing:

> **It's all about trust.** Not blind trust — *investing in your agent's environment* so you can trust that your agents will do the right thing.

That investment is the whole talk. It took her ~6 months to reach the point where she could ship thousands of PRs, "a lot of them in my sleep." You can probably get there faster.

---

## 2. The trust pyramid: where to spend your effort

She draws an **inverse pyramid** of an agent's environment. The wide top is where most of your effort (and the most leverage) should go; it narrows down to prose at the bottom.

```
   most effort    ┌──────────────────────────────────┐
   & leverage     │  ARCHITECTURE & API DESIGN       │  good APIs, refactors,
                  │  "shapes the input"              │  folder structure
                  ├──────────────────────────────────┤
                  │  CONSTRAINTS IN CODE             │  lint rules, type system,
                  │  "makes it impossible"           │  compiler, dependency rules
                  ├──────────────────────────────┤
                  │  VERIFICATION                │  runtime checks, screenshots,
                  │  "proves it actually works"  │  formal proofs, property tests
                  ├──────────────────────────┤
   least effort   │  PROSE                   │  rules, skills, AGENTS.md
   (judgment)     │  "asks the agent nicely" │  — only where code can't decide
                  └──────────────────────────┘
```

| Layer | What goes in it | Why it works |
|---|---|---|
| **Architecture & API design** | Good APIs, refactoring, module boundaries, directory structure | Shapes the input the agent reasons from; removes whole classes of mistakes |
| **Constraints in code** | Lint rules, type systems, compilers, tests | Deterministic, reproducible, enforceable — the agent cannot talk its way around them |
| **Verification** | Runtime checks, screenshots/videos, TLA+, Lean, property-based tests | Catches bugs *and* checks whether the agent understood your intent |
| **Prose** | Rules, skills, `AGENTS.md`, documentation | Needed for genuine judgment calls — but the least reliable layer, so use it last and least |

**The key move:** whenever you correct an agent, ask *"can this become code instead of a sentence?"* A lint rule is far more reproducible and trustworthy than a line added to `AGENTS.md`.

> **Diagram 01:** [The trust pyramid](diagrams/slop-talk-diagrams.html#diagram-01) — the four layers as one shape, with architecture at the wide end.

---

## 3. Your codebase is the biggest input — treat it like a garden

Agents generate output from input, and **your codebase is one of the largest inputs**. So input quality *is* output quality.

The volume change is the reason this matters now:

- **2024:** you came into work and reviewed the **3 pull requests** your colleagues wrote.
- **Today:** it's more like **300**.
- Every engineer is effectively a team of hundreds or thousands of agents, and code arrives as "a continuous stream… almost organic, like a living thing."

### The garden analogy

Your codebase is a garden. Your constraints and guardrails are the concrete foundations that new code grows around. And the job of a software engineer is increasingly **gardening** rather than writing every plant by hand.

The danger: because agents copy what looks like "the established pattern," **any workaround, anti-pattern, deprecated code, or tech debt gets copied by the next agent**. Weeds and pests spread everywhere before you notice.

> **Rule of thumb:** make the codebase as pristine as possible so agents are always copying the good stuff.

---

## 4. Case study: Dune and "enforceable architecture"

**Dune** is the client framework her team built to implement this idea of *organic architecture*. Technically it's not exotic — think **"Next.js for Electron apps."** The interesting part is the **constraints and lint rules** baked into it, encoding hard-won lessons from building desktop apps.

### Lesson 1: nuance is where slop breeds

> "Anything that requires nuance to use well often leads to slop."

Her canonical example: **`useEffect` in React.** It has real use cases, but it's constantly misused — "you need a PhD to use useEffect" — and agents are especially bad at it.

**The fix wasn't a guideline. It was a ban.** `useEffect` is forbidden in product code and only allowed inside specific Dune APIs. The problem is *categorically eliminated* — it never has to be caught in code review again.

### Lesson 2: encode context in the directory structure

In an Electron app like **Cursor**, agents kept importing **main-process code into the renderer**, causing long tasks and UI jank. (Electron splits into a `main` process and a `renderer` process; crossing that line carelessly is a classic performance bug.)

**The fix:** two top-level directories literally named after the two processes — *Electron renderer* and *Electron main* — and imports between them are **banned by the dependency graph analyzer plus lint rules.**

Cheap to set up. One less thing a human ever has to think about again.

---

## 5. Stop writing comments. Write lint rules.

This is the most counterintuitive part of the talk.

Agents use **Markdown** — docs, code comments, rules, skills — as a place to **write justifications for not doing the right thing.** Two related failure modes:

1. They leave a comment explaining why the shortcut is acceptable.
2. They **over-rotate on a small correction**, treating one piece of feedback as an eternal hard rule that can never be broken again.

### The timer story (from Cursor)

Agents loved **imperative timers** — `setTimeout`, `requestAnimationFrame`, `requestIdleCallback` — as quick fixes. They were patching over an **architecture clash between VS Code's imperative style and React's declarative style**.

Two problems:

- **Performance:** rapidly creating and destroying timers in JS triggers heavy garbage collection → lag and jank. The architecture choice made both the *client* and the *agent* slower.
- **Spread:** the worst part was that agents wrote **comments justifying the quick fix**. Before long, timers were everywhere and app performance had collapsed.

### What they changed

- **~99% of code comments are banned.** Comments go stale, humans rarely read them, and they hand the agent an escape hatch to justify the easy wrong thing.
- More importantly: **comments are not enforceable.** "I'll just tell the next agent not to do that" never becomes something you can actually trust.
- Instead: **lint rules with excellent error messages** that tell the agent to fix the **root cause** rather than patch around it.

### The general principle (this is the heart of the talk)

```
Agent does something wrong
        │
        ▼
Can I make this mistake impossible or deterministic?
        │
   ┌────┴─────────────────────────────┐
   ▼                                  ▼
YES → lint rule / type /             NO → a short prose rule
      API redesign / test                 (last resort)
   │
   ▼
Clean up existing bad instances, so agents
don't copy the old pattern
```

Do this consistently and **there is less and less to review** — until "there's nothing left to review," and agents can merge most of their own PRs.

> **Diagram 02:** [Every correction becomes a check](diagrams/slop-talk-diagrams.html#diagram-02) — the same decision, with the two terminal outcomes.

**Concrete principle:** every correction becomes either a deterministic check or an architectural change that eliminates the problem category.

---

## 6. Verification: make the agent prove it works

Verification is what makes autonomy safe. Her team's code review has largely **shrunk into reviewing verification artifacts** — videos, screenshots, diagrams, formal proofs — instead of reading every diff.

### 6.1 Runtime verification & feature maps

"Runtime verification" is just a fancy phrase for **giving the agent a way to run the code itself and use the same debugging tools humans use** — e.g. the **Chrome DevTools Protocol**.

Inside their runtime-verification skills they keep a **feature map**: essentially a *site map of the app from the user's point of view*. It gives humans and agents a **shared vocabulary** — so when you say "the thingy in the left sidebar," the agent doesn't have to guess.

They also build **custom CLIs inside the skills**, so the agent reuses the same CLI/driver every time. Benefits: **fewer tokens** and the driver itself is **testable**.

### 6.2 Formal verification: TLA+ and Lean

- **TLA+** — model-checks major user flows, e.g. **notifications across multiple devices and platforms**.
- **Lean** — proves properties of specific algorithms. Example: they wrote their **own virtualization library** and use Lean to check it won't **flicker or jitter**.

Honest framing: it's **still experimental**, "very promising," already found "quite a few bugs" — but **not a silver bullet**. It's just another layer in the environment.

### 6.3 Property-based UI testing: Bombadil

They've started using **Bombadil**, a property-based testing library for UIs. It generates many interactions and checks that invariants hold. It has **already caught several UI bugs**.

### 6.4 State charts for intent

She built a **`state chart` skill** in her plugin **pstack** ("poteto stack") that **visualizes state machines from the user's point of view**. It's much easier to review alongside videos and screenshots — and it helps check that the agent actually understood how the product is supposed to behave.

---

## 7. Put your tokens where the trust is

She references a tweet from a developer named **Cindy**:

- **Six months ago:** "I can't trust my agents — subtle bugs keep getting merged." What was missing was a **verification process**.
- **Now:** **70% of her daily tokens go into verification.**

Lauren says that tracks with her own experience.

Her framing of why this is suddenly possible:

> None of these techniques are new. They're just **good software engineering tools** — ones that used to be **prohibitively expensive** to understand, write, and maintain. Agents drastically cut that cost.

> "We are entering a **golden age of software testing and verification**," because agents let us test everything to a much greater degree than was ever economical.

---

## 8. The payoff: 11,000 PRs and a 0.5% revert rate

What you get for all that upfront investment, on the Grok Bot team:

| Metric | Result |
|---|---|
| PRs shipped by the team in one month | **11,000** |
| PRs shipped by Lauren personally in one month | **3,000** |
| Revert rate | **~0.5%** — steady (and lower on a relative basis) even as volume exploded |
| Stable client releases | **~once per day** |
| People who contributed ≥1 PR in October | **227** (including drive-by contributors with little context) |
| App performance since launch | **Improved** on startup, typing, opening new chats, switching chats |

Her challenge to the audience: "Isn't this chaos? Isn't this slop?" The revert rate says no. And Grok Bot is **still an Electron app**, so there's a ceiling — yet it's already faster than many other agent UIs. For that velocity and that many contributors, "that's pretty good."

---

## 9. The flywheel: fuzz every release, auto-merge the fixes

Grok Bot is also how they build the **outer loop**: connectors, routines that kick off **Cursor cloud agents** and projects, orchestrating hundreds or thousands of agents.

The example she gives:

1. A new release is cut.
2. Grok Bot **automatically spins up a Cursor project** that **fuzzes the entire application and build**.
3. The agents **run the app like a real user** and find bugs.
4. It **opens a fix PR for each bug**.
5. It **auto-merges** them.

Why is auto-merge acceptable? Because the foundations are good enough that **PRs tend to be good by default**, and most product code no longer requires deep human review.

> **Diagram 03:** [The release flywheel](diagrams/slop-talk-diagrams.html#diagram-03) — one lap as a loop, with the codebase accumulating every fix.

---

## 10. Playbook: what to do before you build a "software factory"

1. **Don't automate first.** A sloppy inner loop, automated, just produces **more slop** — and you burn more and more tokens fixing it, which is expensive.
2. **Fix the codebase first.** Whenever you correct an agent, improve the *code*, not just the prompt.
3. **Turn corrections into lint rules** that prevent *new* occurrences of the anti-pattern.
4. **Then clean up the old occurrences** — otherwise agents keep copying the legacy pattern.
5. **Ban the ambiguous APIs.** If something needs nuance, remove it or wrap it behind a safe API.
6. **Delete the escape hatches** — including comments that justify workarounds.
7. **Make verification strong:** runtime verification, feature maps, reusable CLIs/drivers, screenshots/videos.
8. **Add formal / property-based checks** where invariants matter (TLA+ for flows, Lean for algorithms, Bombadil for UI).
9. **Only then automate the outer loop:** routines, fuzzing, auto-PRs, auto-merge.
10. **Measure the right thing:** revert rate, performance, and review time — not PR count.

> "If your inner coding loop produces slop, then automating that loop just produces more slop."

---

## Key quotes

- "The job of the software engineer… is figuring out how to maintain or even improve the quality of your code while massively increasing your productivity."
- "It's all about trust. Not blind trust, but investing in your agent's environment."
- "The quality of the input really matters, and it just so happens that your codebase is one of the largest inputs."
- "Anything that requires nuance to use well often leads to slop."
- "Comments… give an agent an escape hatch to justify not doing the right thing because it's hard."
- "Whenever you correct your agent, try and do it by improving your codebase first."
- "We are entering a golden age of software testing and verification."
- "When you have solid foundations and good organic architecture, you can turn slop into gold."

---

## Glossary (plain English)

| Term | Meaning |
|---|---|
| **Agent environment** | Everything the agent reads and can do: the repo, rules, tools, linters, tests, runtime access |
| **Lint rule** | An automated code check that fails the build — deterministic and unignorable |
| **Dependency graph analyzer** | A tool that enforces which folders/modules may import from which |
| **Electron main / renderer** | The two processes in an Electron app; mixing them causes jank |
| **Runtime verification** | Letting the agent launch the app and inspect it (e.g. via Chrome DevTools Protocol) |
| **Feature map** | A user-facing map of every feature in the app, used as shared vocabulary |
| **TLA+** | A formal specification language for model-checking concurrent/system behavior |
| **Lean** | A proof assistant; used here to prove algorithm properties (e.g. no virtualization flicker) |
| **Property-based testing** | Generate many random inputs/interactions and assert invariants always hold |
| **Bombadil** | A property-based testing library for UIs |
| **Revert rate** | Share of merged PRs later rolled back — a proxy for shipped-code quality |
| **pstack** | Lauren's "poteto stack" plugin, including the `state chart` skill |

---

## Caveats

- These notes are reconstructed from the video's **auto-generated captions** (the video has no human-written subtitles yet), so a few names and product spellings were normalized: *Grok Bot*, *Dune / Dune APIs*, *pstack*, *Bombadil*.
- The **0.5% revert rate** is described as a *relative* rate that stayed steady as volume grew.
- Formal verification is presented as **experimental**, not a silver bullet.
- The Bret Taylor "Google Maps in a weekend" line is told as an anecdote, not a factual claim.
