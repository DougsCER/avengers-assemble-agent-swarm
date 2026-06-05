# Avengers Assemble — Agent Swarm

Hackathon project. An Avengers-themed take on the [specialist-swarm](https://github.com/rosscrooke/specialist-swarm) hackathon brief: a coordinator agent (Nick Fury) fans work out to specialist sub-agents (the Avengers), each with their own skills. Output is an interactive HTML presentation showing the heroes assembling to "change the world."

## The brief (upstream)

- **Architecture:** coordinator + 3–5 specialist sub-agents + per-specialist Skills.
- **Tech:** Claude Managed Agents (multi-agent), custom Skills, and where useful the pre-built `docx` skill.
- **Time budget:** 60 minutes total. Core build ~25 min, stretch ~20 min, demo ~2 min.
- **Demo shape:** the visible parallelism on the events stream IS the demo. Pair it with the final artifact.

Read the upstream README for the canonical flow before deviating: https://github.com/rosscrooke/specialist-swarm

## Our twist

Instead of a Deal Desk proposal → `.docx`, we are building **"Avengers Assemble: how the heroes change the world"** as an **interactive HTML presentation**. The coordinator orchestrates the heroes; each hero contributes their domain (strategy, science, combat, intel, etc.) to a shared mission; the UI visualises the fan-out and the synthesis.

### Hero → specialist mapping (working draft — adjust as we build)

Pick 3–5. Each gets a skill that matches their lane.

- **Nick Fury** — coordinator. Doesn't do the work; assigns it. Synthesises the final brief.
- **Iron Man (Tony Stark)** — engineering / tech specialist. Skill: systems design, prototyping.
- **Captain America** — strategy & ethics specialist. Skill: mission planning, values check.
- **Black Widow** — intel & recon specialist. Skill: research, competitive scan.
- **Bruce Banner / Hulk** — research / heavy compute specialist. Skill: data crunch, scenario sim.
- **Thor** — diplomacy / external-relations specialist (optional 5th).

Treat this as a sketch — what matters is that each specialist has a clearly different lane and a skill that earns its keep.

### Output: interactive HTML presentation

Not a `.docx`. The deliverable is a single self-contained HTML file (or small bundle) under `outputs/` that:

- Shows each hero "reporting in" with their contribution as the swarm runs.
- Visualises the parallel fan-out (cards lighting up, threads streaming) — this is the "events stream IS the demo" idea, ported to HTML.
- Ends on the synthesised "how we change the world" brief from the coordinator.
- Looks impressive on a projector. Lean into the theme — comic-panel layout, hero portraits, the Avengers palette. Keep it self-contained so the demo doesn't depend on a live API at present time.

## Repo layout (target)

Mirror the upstream structure where it makes sense; deviate where the HTML output demands it.

```
.
├── CLAUDE.md
├── README.md
├── requirements.txt
├── create_specialists.py        # creates the hero sub-agents, writes .specialist_ids.json
├── create_coordinator.py        # creates Nick Fury with the heroes in his roster
├── upload_skills.py             # packages skills/ and uploads via Skills API
├── run_mission.py               # equivalent of run_deal_desk.py — runs the swarm, streams events, writes outputs/index.html
├── skills/                      # one skill per hero
│   ├── stark-engineering/SKILL.md
│   ├── cap-strategy/SKILL.md
│   ├── widow-intel/SKILL.md
│   └── banner-research/SKILL.md
├── synthetic-data/              # the "mission" inputs that trigger the swarm
│   └── mission-brief.md
└── outputs/
    └── index.html               # the interactive presentation
```

## Setup

Workspace API key required (multi-agent is in research preview — workspace may need access).

```bash
pip install -r requirements.txt
export ANTHROPIC_API_KEY="sk-ant-..."
```

## Build order (60 min)

1. **Specialists** — `python create_specialists.py` creates the hero sub-agents, saves IDs to `.specialist_ids.json`.
2. **Coordinator** — `python create_coordinator.py` creates Nick Fury with `multiagent: coordinator` and the heroes in his callable roster.
3. **Skills** — `python upload_skills.py` packages `skills/` and attaches each to its hero.
4. **Mission** — `python run_mission.py` uploads the mission brief, starts a session against the coordinator, streams events, and renders `outputs/index.html`.

## Working notes for Claude

- **Reference, don't reinvent.** Before writing any of the four scripts, fetch the corresponding upstream script and adapt — the multi-agent / Skills API surface is in research preview and easy to get wrong from memory. The upstream repo is the source of truth for API shape.
- **For Anthropic / Claude / multi-agent / Skills API questions: invoke the `claude-api` skill.** Don't answer from memory — the surface area changes and this hackathon depends on getting it right.
- **The HTML is the product.** Spend real time on it. Comic-panel layout, hero cards lighting up as their thread completes, a final "world-changed" panel. Self-contained — inline CSS/JS, no build step, no CDN dependency for the demo.
- **Theme over polish in the prompts.** Each hero's system prompt should sound like the hero (Cap is earnest, Stark is sardonic, Fury is terse) — it makes the demo land. But keep the *task* serious; the output still has to be a coherent brief.
- **Parallelism is the show.** Whatever we build, make sure 3+ heroes can run concurrently and the HTML reflects that. If the fan-out isn't visible, the demo doesn't land.
- **Keep secrets out.** Don't commit `ANTHROPIC_API_KEY` or `.specialist_ids.json` (add to `.gitignore` when scripts land).
- **Time pressure is real.** 60 minutes. Prefer the simplest thing that demos well over the cleanest abstraction. Three similar lines beats a premature framework.
