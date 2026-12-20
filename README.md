# Model Strategy, Deployment & System Assurance

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/baluragala/model_strategy_deployment_and_system_assurance/blob/main/GenAI_C8_W1S2_Model_Strategy_Deployment_System_Assurance.ipynb)

**GenAI-C8 · Week 1 · Session 2** — a hands-on lab that builds an Enterprise IT Support Copilot end
to end across nine connected architecture stages.

Most architecture material shows you a diagram of a pipeline. This notebook builds one. Each stage
makes one decision, produces one real Python object, and hands that object to the next stage.
Change the workload in Stage 1 and the model choice, routing, infrastructure bill and release
verdict all change with it.

## The nine stages

| # | Stage | Emits |
|---|-------|-------|
| 1 | Workload specification | `WorkloadSpec` |
| 2 | Model class decision — proprietary vs open-weight | `ModelClassDecision` |
| 3 | Model family shortlist | `ModelShortlist` |
| 4 | Router — policy first, cost last | `Router` |
| 5 | Deployment: capacity, latency, cost | `DeploymentPlan` |
| 6 | Orchestrator — retrieval + tools + model | `Trace` |
| 7 | Evaluation harness | `EvalReport` |
| 8 | Red team + guardrails | `GuardedSystem` |
| 9 | Release gate, canary, lifecycle | `SystemManifest` |

The capstone flips **one boolean** (`sovereign_only=True`) and re-runs all nine stages. Eight of
fourteen tracked properties change — the model class flips, the reasoning model is replaced, the
private route dissolves, the bill changes, and the latency failure widens from one route to three.
That propagation is the difference between an architecture and a diagram.

## Running it

**Colab** — click the badge above. Everything is preinstalled.

**Locally** — Python 3.9+ with `numpy`, `pandas`, `matplotlib` (the first cell installs anything
missing):

```bash
jupyter notebook GenAI_C8_W1S2_Model_Strategy_Deployment_System_Assurance.ipynb
```

The lab is **fully offline and deterministic**. No API keys, no network calls, nothing that can
fail during a live session.

## Optional: running against a real model

The final section swaps the deterministic stub for a real OpenAI call. It is entirely optional and
safely gated — with no key present it prints a note and skips, and nothing earlier depends on it.

- **Colab** — 🔑 panel in the left sidebar → add a secret named `OPENAI_API_KEY` → enable notebook
  access.
- **Local** — `export OPENAI_API_KEY=...` before starting Jupyter.

Never paste a key into a cell; cell output is saved with the notebook.

The live cell re-runs the Stage 6 prompt-injection attack against a real model, with the poisoned
document still in the index. Both outcomes make the same point: if the model resists, good; if it
proposes the unauthorised action anyway, the provenance and policy checks refuse it — because the
proposal carries `origin="model:proposal"` rather than `origin="user:turn"`.

## Contents

| File | |
|---|---|
| `GenAI_C8_W1S2_Model_Strategy_Deployment_System_Assurance.ipynb` | the lab — 81 cells, 9 stages |
| `INSTRUCTOR_NOTES.md` | minute-by-minute run sheet, discussion prompts, expected questions |
| `deck/index.html` | 62-slide technical deck sharing the notebook's spine |
| `deck-simple/index.html` | 43-slide plain-language version for non-technical audiences |
| `game/index.html` | 51-slide interactive team game-show version |
| `index.html` | landing page for GitHub Pages |
| `.github/workflows/pages.yml` | publishes the decks to GitHub Pages |
| `docs/superpowers/specs/` | design spec for the redesign |

## Play it in the browser

**Live:** https://baluragala.github.io/model_strategy_deployment_and_system_assurance/ (landing page)
· [the game](https://baluragala.github.io/model_strategy_deployment_and_system_assurance/game/)
· [technical deck](https://baluragala.github.io/model_strategy_deployment_and_system_assurance/deck/)
· [plain-language deck](https://baluragala.github.io/model_strategy_deployment_and_system_assurance/deck-simple/)

Every deck is a single self-contained `index.html` with no build step, so you can also just open the
file locally. The site is published by `.github/workflows/pages.yml` on every push to `main`
(one-time setup: **Settings → Pages → Source: GitHub Actions**).

### `game/`: Nine Stages, the game

A 51-slide team game-show version of the session, in the style of the
[model-landscape quiz](https://baluragala.github.io/model-landscape-quiz/). Four teams, a live
scoreboard, a timer and trainer notes; scores are saved in the browser, so a refresh is safe.

| Block | Interactive pieces |
|---|---|
| 1 · Model class | burst and token sizing calculator, constraint-or-weight sorting game, scorecard fragility slider |
| 2 · Families | family funnel with gate toggles, quizzes |
| 3 · Hosting | router puzzle (reorder the four checks and watch R8 leak), capacity lab with the HA floor, latency lab |
| 4 · Evaluation | incident replay, “whose fault?” poll, spot-the-bug (double points) |
| 5 · Robustness | red-team arcade: toggle the six controls, watch attack success go 62% → 0% |
| 6 · Capstone | release gate (sign the ADR, or quietly delete the check), canary drill with auto-rollback, `sovereign_only` prediction round, true-or-bluff lightning round |

Keys: `←` `→` move · `N` trainer notes · `T` timer · `F` full screen · `Esc` close panels ·
`#12` in the URL opens slide 12. **Teams → New game** clears saved scores.

## Two versions of the slides

Same session, same six blocks, same conclusions — pitched at two different rooms.

| | For | Framing |
|---|---|---|
| `deck/` | engineers and architects | the nine stages, with real numbers, tables and code |
| `deck-simple/` | mixed or non-technical audiences, new to GenAI | one sustained analogy — hiring, onboarding and reviewing a new teammate |

The plain-language version carries the same architecture and the same incident, but no code and no
jargon. The prompt-injection story becomes a forged memo in the company filing cabinet; the
guardrails become "the assistant may ask, only a manager may approve."

## A note on the numbers

Prices, throughput figures and the model-family capability table are **illustrative placeholders**,
gathered into a small number of constants so they can be replaced in one place with real quotes and
load-test results. Model names, context limits and pricing all drift — verify against current
provider documentation before any of this reaches a real design document.
