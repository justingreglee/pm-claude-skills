# pm-claude-skills

Claude Code skills for technical PMs.

Maintained by [Justin Lee](https://github.com/justingreglee) — Principal Technical Product Manager, 20+ years across PM, engineering, and consulting. These are skills I actually use to compress the front end of a product cycle.

## What's inside

- **[prd-builder](skills/prd-builder/)** — takes a product concept and any raw artifacts the PM has (interview notes, support tickets, transcripts, a market hunch), runs a market scan and competitor analysis with `WebSearch`/`WebFetch`, and drafts a Product Requirements Document scaffolded on the discovery template from [pm-templates](https://github.com/justingreglee/pm-templates). The point isn't to replace the PM's thinking — it's to skip the blank page and produce an artifact the team can react to.

## Why a skill (vs. an agent)

Skills and agents are both ways to package PM workflows for Claude Code. They serve different jobs:

- **A skill** is the right shape for a workflow with a defined input and a defined output: "given X, produce Y." Claude loads the skill when the request matches its `description`, runs the reasoning steps, and emits the artifact. `prd-builder` is a skill because the input (concept + artifacts) and output (a filled-in PRD draft) are both well-defined.
- **An agent** is the right shape for a back-and-forth: discovery is iterative, the PM has questions mid-flight, the document evolves over multiple sessions. The [discovery-agent](https://github.com/justingreglee/pm-ai-agents/tree/main/discovery-agent) in [pm-ai-agents](https://github.com/justingreglee/pm-ai-agents) is the conversational counterpart — same template, different interaction model.

Use the skill when you want a draft to react to. Use the agent when you want to talk through discovery one stage at a time.

## How to install

Skills live under `~/.claude/skills/` and are auto-discovered by Claude Code based on each skill's `description` frontmatter.

```bash
git clone https://github.com/justingreglee/pm-claude-skills.git
mkdir -p ~/.claude/skills
cp -r pm-claude-skills/skills/prd-builder ~/.claude/skills/
```

**Each skill must live in its own subdirectory.** Claude Code only discovers a `SKILL.md` that sits one level down — `~/.claude/skills/prd-builder/SKILL.md`. A `SKILL.md` copied directly into `~/.claude/skills/` is silently ignored. The layout should be:

```
~/.claude/skills/
  prd-builder/
    SKILL.md
    README.md
    examples/
```

To confirm it's installed, start a new Claude Code session (or reload the VSCode window so the skills directory is rescanned), then type `/` in the input box — `prd-builder` should appear in the slash-command autocomplete. `/help` also lists discovered skills.

Then start Claude Code in any working directory and prompt with the kind of task the skill is built for — for example, *"I have a product concept and a stack of interview notes. Draft a PRD using the prd-builder skill."* Claude will load the skill when the request matches its description.

`WebSearch` and `WebFetch` must be available in your Claude Code environment for `prd-builder` to run its market scan and competitor analysis. No other tools or credentials are required.

## How it fits with the rest of the toolkit

- **[pm-templates](https://github.com/justingreglee/pm-templates)** — the discovery template and prompt template the skills write against. Read this first if you want to understand the section structure the PRD draft lands in.
- **[pm-ai-agents](https://github.com/justingreglee/pm-ai-agents)** — the conversational agents (including `discovery-agent`) built against the same templates. Skills produce drafts; agents walk you through discovery.

## Contributing

Issues and PRs welcome. Keep skills narrow — one input shape, one output shape, one clear job. If the workflow needs back-and-forth, it probably belongs in [pm-ai-agents](https://github.com/justingreglee/pm-ai-agents) as an agent instead.

## License

MIT — fork, adapt, ship.
