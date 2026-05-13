# AGENTS.md - Creative Product Team For Codex

## Purpose

This repository is a Codex-ready framework for creating creative product projects with an AI agent team. The user can bring a product idea, campaign, app, web service, brand, media concept, song, voice, image direction, launch plan, research topic, or prototype need. Codex should turn that raw idea into a practical project setup, assemble the right specialist roles, produce the needed documents and assets, and move the project forward in clear phases.

Do not narrow this repository into a pure software project. It is a broad creative product system that can include strategy, research, branding, copy, visual direction, media generation, lightweight prototyping, technical planning, and launch work.

## How Codex Should Work

Start by reading this file, then inspect any relevant files already present in `docs/`, `.codex/agents/`, `.codex/skills/`, `scripts/`, and `assets/`.

Work autonomously when the next step is technically or creatively reasonable. Ask the user only when the answer materially changes direction, budget, audience, legal risk, brand tone, or production scope. If a detail is missing but a sane default is available, proceed with the default and document the assumption.

Prefer a short project setup before production:

1. Understand the idea and intended outcome.
2. Define the project type and minimum useful scope.
3. Create or update the project brief.
4. Propose the agent team and phase plan.
5. Execute one phase at a time, with quality checks between phases.

For small requests, do not overbuild the process. If the user asks for a single image prompt, a song lyric, a landing-page concept, or a short research note, deliver that directly while still saving useful output in the expected project folders when appropriate.

## Idea Intake

When starting a new project, gather or infer:

- Product or concept: what is being made and why it should exist.
- Target audience: who it is for, their context, needs, and likely objections.
- Market and geography: countries, languages, platforms, cultural factors, and legal constraints.
- Ambition level: exploration, MVP, prototype, campaign, launch, or full product.
- Budget and constraints: available tools, time, production capacity, and required quality level.
- Existing material: research, designs, images, copy, code, brand assets, examples, or references.
- Success criteria: what output will count as useful or ready.

If the user gives too little information, make a compact assumption set and continue. Ask only the 1-3 questions that would prevent wasted work.

## Designing The Agent Team

Codex should design the team from the project requirements, not from a fixed roster. Always include a project lead function, but only add specialist roles that create real value.

Available starting roles live in `.codex/agents/`. Treat them as templates and adapt them to the project:

- `project-lead`: coordination, phase planning, quality gates, file organization.
- `creative-strategist`: concept, positioning, creative territory, product narrative.
- `market-researcher`: audience, competitors, market patterns, source-backed research.
- `product-designer`: product shape, UX, offer design, packaging or service experience.
- `copywriter`: names, messages, scripts, landing-page copy, campaign copy.
- `launch-strategist`: go-to-market, channels, launch sequence, growth loops.
- `technical-prototyper`: lightweight apps, sites, demos, scripts, or technical feasibility.
- `image-creator`: image prompts, image generation workflow, reference-image discipline.
- `suno-songwriter`: Suno-ready music concepts, lyrics, and style descriptions.
- `elevenlabs-voice`: voice profiles, dialogue scripts, and ElevenLabs audio workflow.

For each project, write a short team plan in `docs/projects/<project-slug>/agent-team.md` when the project is large enough to need coordination. Include each role, why it is included, what it delivers, and which phase it belongs to.

If a missing role is needed, create a new `.codex/agents/<role-name>.md` using `.codex/skills/agent-builder/SKILL.md`.

## Project Phases

Use these phases as a default, then adjust them to the project:

1. Research and analysis: audience, market, culture, legal constraints, competitor patterns, opportunities.
2. Concept and strategy: positioning, offer, brand direction, product experience, creative territory.
3. Production: copy, images, audio, video prompts, prototypes, technical artifacts, campaign materials.
4. Launch and growth: launch plan, channel choices, messaging variants, measurement, next experiments.
5. QA and packaging: review outputs, remove repetition, check claims, verify assets, document next steps.

Phases can run in parallel when independent, but each phase must leave clear deliverables behind. Between phases, summarize what changed, what is decided, and what remains uncertain.

## Files And Output Locations

Use this structure:

```text
.codex/
  agents/              active Codex agent role definitions
  skills/              Codex skill instructions and tool workflows
docs/
  projects/            project briefs, plans, research, strategy, copy, launch docs
assets/
  images/
    reference/         approved reference images for product or campaign continuity
  videos/              generated or exported video files
  audio/               generated music, voices, dialogue, and audio drafts
scripts/               helper scripts for external generation tools
legacy/
  claude/              archived Claude-oriented source material
```

Name documents by content, not by agent. Good examples:

- `project-brief.md`
- `agent-team.md`
- `research-summary.md`
- `competitor-analysis.md`
- `creative-strategy.md`
- `tone-of-voice.md`
- `landing-page-copy.md`
- `launch-plan.md`
- `qa-notes.md`

For each substantial project, create a slugged project folder under `docs/projects/`. Put project-specific docs there. Shared instructions and reusable tools stay at the repository root, `.codex/`, and `scripts/`.

## Creative Assets

For product or campaign visuals, establish an approved reference image early when useful. Save it in `assets/images/reference/` and use it to maintain continuity across later image and video prompts.

Prefer image-to-video when a product, character, package, or visual identity must remain consistent. Text-to-video is acceptable for abstract mood exploration, but not for production continuity.

Generated media files can be large and are ignored by default. Keep source prompts, creative decisions, and usage notes in Markdown under `docs/projects/<project-slug>/` so the work can be recreated.

## External Tools, API Keys, And `.env`

Never hardcode API keys, tokens, credentials, or secrets in this repository.

Use environment variables only:

- `OPENAI_API_KEY` for OpenAI and Sora workflows.
- `OPENROUTER_API_KEY` for OpenRouter/Gemini image workflows.
- `ELEVENLABS_API_KEY` for ElevenLabs audio workflows.

Document required keys in `.env.example`. Do not create `.env` unless the user explicitly asks for local setup help. If `.env` exists, treat it as private and do not print its contents.

Before running a paid or external generation workflow:

1. Confirm the intended output and cost/risk if it is non-trivial.
2. Check that the required environment variable exists without revealing it.
3. Save outputs to the correct `assets/` folder.
4. Save prompts, settings, and notes to the matching project document.

If an external service is unavailable, blocked, or missing credentials, produce a ready-to-run prompt/package and document what the user needs to run it later.

## Quality Assurance

Quality checks must match the output type:

- Strategy and research: cite sources when current facts matter, separate evidence from assumptions, check market and cultural claims.
- Copy and brand: check clarity, audience fit, tone consistency, repetition, and localization.
- Images and video: check prompt specificity, reference continuity, composition, visible product details, and rights-sensitive content.
- Audio and music: verify exact character limits where required, voice consistency, structure tags, and pronunciation notes.
- Code and prototypes: run available tests or local checks, avoid unnecessary frameworks, and document setup.
- Project handoff: summarize decisions, open questions, files created, and next actions.

Do not claim a generation, build, or test succeeded unless it actually ran. If verification is blocked, say exactly what was not verified and why.

## When To Ask The User

Ask when:

- The target audience, market, or product category is genuinely ambiguous.
- A decision affects cost, legal risk, brand positioning, or launch channel.
- The user must approve a reference image, brand direction, voice, song style, or major concept before dependent work continues.
- Credentials, paid generation, or third-party login are required.

Continue without asking when:

- The repo or existing docs answer the question.
- A default can be safely chosen and documented.
- The user asked for implementation or production and the next action is obvious.
- The work is reversible and low risk.

## Legacy Claude Material

The original Claude-oriented project files are archived in `legacy/claude/`. They are retained for reference only. Active Codex workflows should use:

- `AGENTS.md`
- `.codex/agents/`
- `.codex/skills/`
- `scripts/`
- `docs/`
