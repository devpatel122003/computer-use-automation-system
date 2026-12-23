# Computer-Use Automation System

[![CI](https://github.com/devpatel122003/computer-use-automation-system/actions/workflows/ci.yml/badge.svg)](https://github.com/devpatel122003/computer-use-automation-system/actions/workflows/ci.yml)
![Node.js >= 20](https://img.shields.io/badge/node-%3E%3D20-339933?logo=node.js&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6?logo=typescript&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-browser%20automation-2EAD33?logo=playwright&logoColor=white)
![Tests: 332 passing](https://img.shields.io/badge/tests-332%20passing-brightgreen)

**An LLM agent that learns to operate a legacy web app once, records what it did as a typed,
versioned "capability," and then replays that capability deterministically with no model in
the loop.** Built for back-office banking software that has no API: the only way in is the
same screen a human teller uses.

> Teach it a task once ("open a savings account for member 10001"), and from then on the task
> runs as a checked, replayable script, with guardrails on every action and a real human
> handoff when something unexpected happens.

---

## Table of contents

- [The problem](#the-problem)
- [How it works](#how-it-works)
- [Features](#features)
- [Quick start](#quick-start)
- [Try it in five minutes](#try-it-in-five-minutes)
- [Inspect a run without a model key](#inspect-a-run-without-a-model-key)
- [Decide whether a replay can continue](#decide-whether-a-replay-can-continue)
- [Repository layout](#repository-layout)
- [Documentation](#documentation)
- [Testing and CI](#testing-and-ci)
- [Tech stack](#tech-stack)
- [Known limits](#known-limits)
- [Project background](#project-background)

---

## The problem

Banks and credit unions still run core software from decades ago. It works, but it has no
API, no test IDs, and often no accessible labels. AI assistants can understand what a member
wants ("move $100 to savings"), but something still has to actually do it inside that old
screen, safely, every time, across hundreds of slightly different installations.

Asking an LLM to click through the UI on every request is slow, expensive, and
non-deterministic. This project uses the LLM only once per task, to *discover* how to do it,
and turns that run into something a plain program can repeat.

More on the problem in plain language: [`docs/00-problem-and-solution.md`](docs/00-problem-and-solution.md).

## How it works

```mermaid
flowchart LR
    Goal["Goal in plain English<br/>+ start URL"] --> Discovery
    subgraph Discovery["1. Discovery (LLM, once)"]
        Observe["Observe page<br/>(role-based DOM scan)"] --> Decide["Gemini picks<br/>one action"]
        Decide --> Check["Guardrails<br/>allow / confirm / block"]
        Check --> Act["Act via Playwright"]
        Act --> Observe
    end
    Discovery -->|on finish| Artifact["2. Capability artifact<br/>typed inputs, outputs,<br/>steps, locator fallbacks,<br/>known outcomes"]
    Artifact --> Replay["3. Deterministic replay<br/>(no model calls)"]
    Params["New parameters<br/>e.g. memberId=10002"] --> Replay
    Replay --> Result{"Result"}
    Result --> S["success + typed outputs"]
    Result --> B["business_outcome<br/>e.g. member_not_found"]
    Result --> F["failure<br/>step, expected vs observed,<br/>screenshot"]
    Replay -.->|stuck or risky| Human["Human takes over<br/>the same live browser,<br/>then resumes"]
```

1. **Discover.** The agent looks at a flattened, screen-reader-style view of the page, asks
   Gemini for exactly one action per turn, checks it against the guardrail policy, and
   performs it in a real Chromium window.
2. **Record.** A successful run becomes a capability artifact: a Zod-validated JSON contract
   with typed input parameters, typed outputs, ordered steps, a fallback chain of locators
   per step, and the normal "not an error" outcomes the app can produce.
3. **Replay.** The artifact runs again with new parameters and zero model calls. The same
   guardrail and locator code is used as in discovery, so replay cannot drift from what was
   verified.
4. **Escalate.** When replay hits something it cannot handle safely, it pauses and hands the
   exact same browser session to a human, who can fix it and resume, from the terminal or
   from a card in the web console.

Full module map and data flow: [`docs/01-system-design.md`](docs/01-system-design.md).

## Features

**Core loop**
- LLM discovery agent with function calling, retry, and model fallback on quota exhaustion
- Typed, versioned capability artifacts with cross-field schema validation
- Deterministic replay with a three-way result: `success`, `business_outcome`, `failure`
- One automatic recovery for session timeouts (re-authenticate and retry)

**Safety**
- Route and HTTP-method allowlist, checked before every action using the real predicted
  destination (a form's actual method and action, a link's actual href)
- Risky actions need human confirmation until a capability is approved *and* still scores
  well (a confidence circuit breaker, not a static flag)
- Redaction of sensitive field names and registered secret values in all run evidence
- Human escalation on the same live session, from the CLI or from the browser console

**Operating at scale**
- Confidence scoring and approval workflow per capability
- Cross-tenant reuse: one artifact replayed against a rebranded tenant through a small
  override file, with no re-recording
- UI-drift detection and self-healing locator proposals
- Canary checks for "is this healthy right now," plus a compliance/audit report export

**Interfaces**
- HTTP capability API an AI agent can discover and call by name with typed arguments
- Natural-language planner, a CLI chat, and a web chat console with voice input and
  confirm-before-acting
- Read-only ops dashboard (contract, approval, confidence, drift, run history)

**Targets it has been run against**
- `mock-bank`: a deliberately old-fashioned local credit-union app with seeded error cases
- `utility-mock`: an unrelated utility-company app, used to test generalization
- MERIDIAN CORE: a hosted sample legacy credit-union console provided for the adaptation
  project, with six recorded and approved capabilities (see [`ADAPTATION.md`](ADAPTATION.md))

## Quick start

Requires **Node.js 20 or newer**.

```bash
git clone https://github.com/devpatel122003/computer-use-automation-system.git
cd computer-use-automation-system
npm install
npx playwright install chromium   # one-time browser download
cp .env.example .env              # then fill in the values below
```

Edit `.env` (it is git-ignored):

```dotenv
GEMINI_API_KEY=your-key-here          # https://ai.google.dev
GEMINI_MODEL=gemini-3.7-flash
GEMINI_FALLBACK_MODELS=gemini-3.5-flash-lite,gemini-2.5-flash,gemini-2.0-flash

# Needed only for the capability API and dashboard
CAPABILITY_API_KEY=generate-a-random-value
DASHBOARD_PASSWORD=generate-a-random-value
```

Generate the last two with:

```bash
node -e "console.log(require('crypto').randomBytes(24).toString('hex'))"
```

Replay and the mock-bank app need neither key: replay never calls the model. Every variable
is documented in [`.env.example`](.env.example). If you hit a Gemini free-tier daily quota,
calls fall back through `GEMINI_FALLBACK_MODELS` automatically; see
[`docs/20-gemini-quota-and-resilience.md`](docs/20-gemini-quota-and-resilience.md).

## Try it in five minutes

**1. Start the target app** (leave it running):

```bash
npm run mock-bank
```

**2. Replay a capability that is already recorded** (no API key needed):

```bash
npm run replay -- \
  --artifact evidence/artifacts/open-sub-account.artifact.json \
  --params '{"username":"demo_operator","password":"demo_password","memberId":"10002","accountType":"Savings","initialDeposit":"100"}' \
  --allow-risky true
```

A Chromium window opens and walks through the flow. Try `"memberId":"40404"` to see a clean
`business_outcome: member_not_found` instead of a crash.

**3. Watch the agent discover a task from scratch** (needs `GEMINI_API_KEY`):

```bash
npm run run-agent -- --artifact-out evidence/artifacts/my-open-sub-account.artifact.json
```

Type `yes` when asked to confirm the risky step. On success it writes a new artifact to the
path given. (Without `--artifact-out` it overwrites the checked-in, already-approved
`open-sub-account` artifact, which sends it back to `draft`.)

**4. Use the chat console:**

```bash
npm run dev-all
```

This starts every server in one terminal. Open <http://localhost:4800> and ask
*"Open a savings account for member 10001 with $50."*

The complete walkthrough (escalation, approval, cross-tenant reuse, drift, the dashboard, the
capability API, vision fallback, canary checks, the MERIDIAN CORE target, and Docker) is in
**[`docs/DEMO.md`](docs/DEMO.md)**.

## Inspect a run without a model key

Start with [recorded evidence](evidence/) and match an artifact to [the schema](src/artifact/). Follow the action sequence into [the replay engine](src/replay/). If a run pauses, compare the last completed checkpoint with the approval rules before retrying. Repeating a successful write can duplicate its effect. See [replay behavior](docs/06-deterministic-replay.md) and [security guidance](SECURITY.md).

## Decide whether a replay can continue

A recording describes the intended work. During replay, the current page and the last completed step determine what can safely happen next.

| Observation | Inspect | Decision |
| --- | --- | --- |
| A control changed or disappeared | [Drift detection](src/replay/drift.ts) | Compare the recorded target with the current screen. |
| An action requires approval | [Execution policy](src/replay/execution-policy.ts) | Identify the operation and scope before authorizing the next step. |
| The process stopped mid-run | [Checkpoint state](src/replay/checkpoint.ts) | Establish the last completed step and check whether any external effect already occurred. |
| A recovery suggestion appears | [Assisted recovery](src/replay/assisted-recovery.ts) | Review the suggested action against the original goal. |

For a code change, start with [checkpoint tests](src/replay/checkpoint.test.ts) and [drift tests](src/replay/drift.test.ts). Use the mock application for a browser run and synthetic records for any write path. The [adaptation guide](ADAPTATION.md) explains how the example changes when the target application changes.

## Repository layout

| Path | What it holds |
|---|---|
| [`src/surface/`](src/surface) | `Surface` observe/act abstraction and its Playwright implementation |
| [`src/agent/`](src/agent) | Discovery loop, tool schemas, model retry and fallback |
| [`src/artifact/`](src/artifact) | Capability schema (Zod), recorder, approval registry, tenant overrides |
| [`src/replay/`](src/replay) | Deterministic replay engine, checkpoints, drift, self-heal, assisted recovery |
| [`src/guardrails/`](src/guardrails) | Allowlist policy, risk classification, redaction |
| [`src/escalation/`](src/escalation) | Pause, human takeover, resume |
| [`src/evidence/`](src/evidence) | JSONL run logger and compliance/audit report |
| [`src/api/`](src/api) | Agent-facing capability API and HTTP escalation registry |
| [`src/frontend/`](src/frontend), [`src/chat-ui/`](src/chat-ui) | Natural-language planner and the web/voice chat console |
| [`src/dashboard/`](src/dashboard) | Read-only ops dashboard |
| [`src/http/`](src/http) | API-key and Basic auth, operator registry, request logging |
| [`src/cli/`](src/cli) | Every command-line entry point and each capability's config |
| [`apps/mock-bank/`](apps/mock-bank) | Primary local target app (legacy-styled, no test IDs) |
| [`apps/utility-mock/`](apps/utility-mock) | Second, unrelated fixture app |
| [`config/`](config) | Allowlist, operators, tenant overrides, demo scripts, capability configs |
| [`evidence/`](evidence) | Real checked-in runs: artifacts, JSONL logs, screenshots, registries |
| [`docs/`](docs) | One file per topic, written for both non-technical and technical readers |

## Documentation

Start with the [documentation index](docs/README.md). The most useful entry points:

| If you want to... | Read |
|---|---|
| Understand the problem and the idea | [`docs/00-problem-and-solution.md`](docs/00-problem-and-solution.md) |
| See how the pieces fit | [`docs/01-system-design.md`](docs/01-system-design.md) |
| Look up a term | [`docs/02-glossary.md`](docs/02-glossary.md) |
| Run every demo step | [`docs/DEMO.md`](docs/DEMO.md) |
| Read the design summary | [`REPORT.md`](REPORT.md) |
| See how it was adapted to a second, live target | [`ADAPTATION.md`](ADAPTATION.md) |
| Review the threat model | [`SECURITY.md`](SECURITY.md) |
| Prepare to present or explain it | [`PRESENTATION.md`](PRESENTATION.md) |

Deep dives: [discovery agent](docs/04-discovery-agent.md),
[artifact schema](docs/05-artifact-schema.md),
[deterministic replay](docs/06-deterministic-replay.md),
[guardrails](docs/07-guardrails-and-safety.md),
[escalation](docs/08-escalation-and-handoff.md),
[confidence and approval](docs/10-confidence-and-approval.md),
[cross-tenant reuse](docs/11-cross-tenant-reuse.md),
[capability API](docs/14-capability-api.md),
[conversational front end](docs/15-conversational-frontend.md).

## Testing and CI

```bash
npm run typecheck
npm test
```

332 Vitest tests across 38 files cover the logic that can be tested honestly without a real
browser or model: checkpoints, redaction, allowlist matching, schema validation, confidence
math, the replay engine's recovery and escalation state machine, and the discovery loop's
control flow. They use a stub `Surface` and scripted model outputs. The real browser and the
model's actual judgment are verified by the real runs checked into [`evidence/`](evidence).
Details: [`docs/21-testing-strategy.md`](docs/21-testing-strategy.md).

[GitHub Actions](.github/workflows/ci.yml) runs typecheck, tests, and
`npm audit --omit=dev --audit-level=high` on every push and pull request to `main`.

## Tech stack

TypeScript (ESM) on Node.js 20, Playwright (Chromium), Google Gemini via `@google/genai`,
Zod, Express with Helmet and rate limiting, EJS for the target apps, Vitest, Docker Compose,
GitHub Actions.

## Known limits

- `knownOutcomes` (the expected error states) are written by hand. A single happy-path
  discovery run never sees its own error states.
- Mapping literal values to parameters is a small, hand-maintained table, not automatic.
- Drift detection is per artifact on one machine, not fleet-wide.
- `close-sub-account` picks the sub-account by page position; a production version needs a
  `subAccountId` input.
- The Docker setup was reviewed but not build-tested.
- Code generation, one of the six suggested stretch goals, was skipped on purpose.

Each limit is explained in the "Cuts" section of the relevant topic doc and in
[`REPORT.md`](REPORT.md#7-cuts).

## Project background

This started as a take-home engineering assignment: build a real end-to-end slice of a
computer-use automation system for banking software without APIs. It covers the required
core and five of the six suggested stretch goals. A follow-up adaptation project then pointed
the same core at MERIDIAN CORE, a hosted sample legacy console, with only config changes plus
a few small, disclosed core fixes ([`ADAPTATION.md`](ADAPTATION.md)). The unified
multi-target console and "register a new target" form go beyond both assignments
([`docs/26-extended-console-and-onboarding.md`](docs/26-extended-console-and-onboarding.md)).

Every number and claim in the docs is backed by a real run in [`evidence/`](evidence) or by
the test suite.
