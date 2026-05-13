# Create Agentic Product

A Codex-oriented framework for turning a product or creative idea into a coordinated agent-team project.

Use it for apps, web services, brands, campaigns, images, video ideas, songs, voices, launch plans, research, copy, and lightweight prototypes. The core idea is simple: the user brings an idea, Codex analyzes the need, designs the right specialist team, and drives the project through practical phases.

## How To Use It In Codex

Start a Codex thread in this repository and describe the idea you want to develop. Codex should read `AGENTS.md`, create a compact project brief, propose the right agent team, and then run the work phase by phase.

For larger projects, Codex will save project files under:

```text
docs/projects/<project-slug>/
```

Useful starting outputs are usually:

- `project-brief.md`
- `agent-team.md`
- `workplan.md`
- `research-summary.md`
- `creative-strategy.md`
- `launch-plan.md`

## Agent Team

Active Codex agent definitions are in `.codex/agents/`.

The team is not fixed. Codex should choose roles based on the idea. A software prototype might need product, UX, technical, and launch roles. A campaign might need strategy, copy, image, video, music, and voice roles.

## Assets

Generated or collected media belongs in:

```text
assets/images/reference/
assets/videos/
assets/audio/
```

Reference images should be approved before they are reused for later image or video generation. Generated media files are ignored by default so large files do not accidentally enter Git history.

## External Keys

Do not commit secrets. Copy `.env.example` to `.env` only for local use, then add your real keys there.

Supported environment variables:

```text
OPENAI_API_KEY=
OPENROUTER_API_KEY=
ELEVENLABS_API_KEY=
```

Codex should never hardcode keys. If a key is missing, it should prepare prompts or instructions that can be run later.

## What Is Included

- `AGENTS.md`: main Codex operating instructions.
- `.codex/agents/`: reusable role definitions.
- `.codex/skills/`: reusable skill workflows.
- `scripts/`: helper scripts for image, video, and dialogue generation.
- `legacy/claude/`: archived Claude-oriented version for reference.

See `docs/codex-project-analysis.md` for the migration notes.
