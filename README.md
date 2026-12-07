# skills

A collection of Agent Skills for Claude Code and other agents that support the `SKILL.md` format.

## Layout

Each skill lives in its own folder:

```
skills/
  <skill-name>/
    SKILL.md        # frontmatter (name, description) + instructions
    ...             # optional scripts, references, assets
```

## Install

With the [skills CLI](https://skills.sh):

```sh
# pick from a list
npx skills add ayoubben18/skills

# install one skill
npx skills add ayoubben18/skills --skill tdd
npx skills add ayoubben18/skills --skill challenge-tests
npx skills add ayoubben18/skills --skill issue-to-pr
npx skills add ayoubben18/skills --skill ticket-walkthrough
npx skills add ayoubben18/skills --skill adopt-or-build
npx skills add ayoubben18/skills --skill communicate
npx skills add ayoubben18/skills --skill holy-grail-of-writing
npx skills add ayoubben18/skills --skill video-craft

# ultra-proto needs its three dependencies installed alongside it
npx skills add ayoubben18/skills --skill ultra-proto --skill prototype --skill mobile-native --skill frontend-design

# install everything, for every agent, no prompts
npx skills add ayoubben18/skills --all

# install globally (user-level) instead of into the current project
npx skills add ayoubben18/skills --skill tdd -g
```

Update later with `npx skills update`. Or copy a skill folder into `~/.claude/skills/` (personal) or `.claude/skills/` (per project).

## Skills

| Skill | Description |
| --- | --- |
| [tdd](skills/tdd) | Test-driven development: use-case-driven, red → green tests. |
| [challenge-tests](skills/challenge-tests) | Audit existing tests for gaps, weak assertions, redundancy and bloat. |
| [issue-to-pr](skills/issue-to-pr) | Take an issue or idea from root cause to a green, reviewed PR, merged on approval. |
| [ticket-walkthrough](skills/ticket-walkthrough) | Walk a newcomer through a ticket in unfamiliar code, then coach them while they build it. |
| [adopt-or-build](skills/adopt-or-build) | Find healthy open-source libraries for each piece of a feature, or decide to build it. |
| [communicate](skills/communicate) | Talk to the user like a person: point first, one idea at a time, then stop and let them steer. |
| [holy-grail-of-writing](skills/holy-grail-of-writing) | Paragraphs that read well on the first pass: point first, one concrete example, plain words, and none of the patterns that make text sound AI-written. |
| [video-craft](skills/video-craft) | Make product and launch videos feel human-paced and premium: learn the product, agree on the scenes first, then pacing, voice, music and picture rules. |
| [ultra-proto](skills/ultra-proto) | Three high-effort subagents each build a plain-HTML prototype of a UI piece in the project's theme and app shell, behind a picker. Needs `prototype`, `mobile-native` and `frontend-design`. |
| [prototype](skills/prototype) | Build several genuinely different versions of a UI piece behind a live picker. By [Emil Kowalski](https://github.com/emilkowalski/skill), MIT. |
| [mobile-native](skills/mobile-native) | CSS and meta-tag fixes that make a web app feel native on a phone. By [Emil Kowalski](https://github.com/emilkowalski/skill), MIT. |
| [frontend-design](skills/frontend-design) | Distinctive, intentional visual design for new UI. From [Anthropic's Claude plugins](https://github.com/anthropics/claude-plugins-official), Apache 2.0. |
