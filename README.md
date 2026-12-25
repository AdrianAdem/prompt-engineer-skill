<div align="center">

<img src="docs/hero-v2.png" alt="prompt-engineer — From a rough request to a structured prompt, test cases and evaluation criteria." width="100%"/>

<br>

### From a rough request to a structured prompt, test cases and evaluation criteria.

<br>

<a href="#install"><img src="https://img.shields.io/badge/Agent%20skill-Claude%20Code-548BEE?style=for-the-badge&logo=anthropic&logoColor=white" alt="Agent skill: Claude Code"/></a> <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-548BEE?style=for-the-badge" alt="License: MIT"/></a> <a href="#running-the-evals"><img src="https://img.shields.io/badge/Includes-Linter%20%2B%20evals-548BEE?style=for-the-badge" alt="Includes: Linter + evals"/></a> <a href="https://github.com/AdrianAdem/prompt-engineer-skill"><img src="https://img.shields.io/badge/Source-GitHub-737C88?style=for-the-badge&logo=github&logoColor=white" alt="Source: GitHub"/></a>

<br><br>

<a href="#does-it-work">Does it work</a> &nbsp; · &nbsp; <a href="#install">Get started</a> &nbsp; · &nbsp; <a href="#license">License</a>

<br><br>

</div>

An Agent Skill that turns a request into a structured prompt, together with
the test cases and success criteria needed to tell whether it works. It also
works the other way round: when the request is the work itself, the skill
supplies the structure for doing it and for briefing subagents, without handing
back a document about it.

    /prompt an extractor for support tickets, running at volume

Without the skill you get a prompt. With it you get a prompt that names its
target model class and effort setting, delegates schema enforcement to the API
instead of asking for JSON in prose, carries an uncertainty field because nobody
re-reads three thousand classifications a day, and ships with a seed set sized
to the volume rather than three illustrative cases.

Before any of that it asks a question the other skills skip: is a prompt the
right artifact at all? A rule that must hold every time is a hook, not a
paragraph in a config file. Something you intend to paste again next week is a
skill, not a prompt that drifts across copies.

<br>

## Four modes

**Create** writes a new prompt. **Revise** improves an existing one and shows a
changelog rather than silently rewriting it, because odd-looking lines often
encode a requirement learned from a failure. **Migrate** moves a working prompt
to a different model without conflating the model change with prompt changes.
**Execute** is for the agent itself: the person asked for the work, not for a
document about it.

<br>

## What it does that other prompt skills do not

- **Routes before it writes.** Prompt, hook, skill, subagent, or config file.
  The placement decides whether an instruction takes effect at all, and it is
  the most expensive thing to get wrong in an agent harness.
- **Treats model class as model times effort.** A frontier model pinned to
  minimal reasoning wants explicit steps, not goal-level guidance, and defaults
  shift between model generations. An unpinned effort setting is an unknown
  class, not an assumed one.
- **Separates a model change from a prompt change.** Migrate mode switches the
  model with the prompt untouched, pins effort, takes a baseline, and only then
  tunes, one change per measurement.
- **Ships code, not only prose.** A linter that catches the anti-patterns a
  regex can see, and a flattener that turns the skill into a single system
  prompt for platforms with no skill mechanism.
- **Ships its own evals**, runnable in the real harness against a no-skill
  baseline, and a benchmark that reports its losses.

<br>

## Does it work

[`benchmark/`](benchmark/) holds three rounds against three other public
prompt-engineering skills, on the same two tasks, with a blinded LLM judge and
documented rubric versions. The raw answers and the task prompts are in the
repo.

Two results worth knowing before you install anything.

**This skill wins the routing task and loses the eval-design task.** On "enforce
a rule on every commit so an agent cannot route around it" it placed first under
both Opus judges, and the judge's reason was the artifact routing: the agent hook
and the git hook call the same script, `--no-verify` is blocked, and the test
case requires the bypass to fail. On "build a classifier prompt for volume" it
lost to Jeffallan's skill in all three rounds.

**The aggregate ranking from that benchmark is noise, and the benchmark says
so.** Rounds 1 and 2 used the same answers and the same rubric and differed only
in the judge instance and the labels; three of four positions moved. The same
unchanged answer went from first to third when the judge's model changed. Only
before-and-after comparisons inside one run mean anything, which is exactly how
the one attributable improvement was measured: rewriting
[`references/evaluation.md`](prompt-engineer/references/evaluation.md) moved
this skill's answer from last place to second, same run, same judge.

<br>

## Install

**Claude Code**, as a plugin, so improvements reach you as updates:

    /plugin install prompt-engineer --marketplace AdrianAdem/prompt-engineer-skill

That works in one step on Claude Code 2.1.275 or later. On older versions, add
the marketplace first:

    claude plugin marketplace add AdrianAdem/prompt-engineer-skill
    claude plugin install prompt-engineer@prompt-engineer-skill

Claude Code does not auto-update third-party marketplaces unless you turn it
on. Do it once: run `/plugin`, open the **prompt-engineer-skill** marketplace,
and choose **Enable auto-update**. Otherwise
`claude plugin update prompt-engineer@prompt-engineer-skill` fetches the latest
release by hand. Either way, the new version applies after a restart.

The plugin includes a slash command for when you know you are working on a
prompt:

    /prompt-engineer:prompt an extractor for support tickets, running at volume
    /prompt-engineer:prompt revise <existing prompt>
    /prompt-engineer:prompt migrate <target model> <existing prompt>

The skill also triggers on its own description, which covers the case where you
do not think of your task as a prompting task at all.

**Codex, Cursor and other agents** that read Agent Skills:

    npx skills add AdrianAdem/prompt-engineer-skill
    npx skills update

The second command is how you get updates there; nothing updates on its own.

Codex CLI 0.176.0 and later shows the model only a skill's name by default, not
its description, so the skill may not start by itself there. Call it with
`$prompt-engineer`, or restore the descriptions in `~/.codex/config.toml`:

    [features]
    omit_skill_descriptions = false

**By hand**, into `~/.claude/skills/` for Claude Code or `~/.agents/skills/`
for Codex: `cp -r prompt-engineer <that directory>`. A copy never updates, so
prefer one of the routes above, or symlink a clone and `git pull`.

<br>

## Layout

    .claude-plugin/marketplace.json     the marketplace Claude Code installs from

    prompt-engineer/
    ├── .claude-plugin/plugin.json      plugin manifest and version
    ├── SKILL.md                        core workflow and anti-patterns
    ├── references/
    │   ├── artifact-routing.md         prompt vs hook vs skill vs subagent
    │   ├── model-classes.md            capability signatures and effort settings
    │   ├── delivery-mechanics.md       turn placement, structured output, caching
    │   ├── tested-lines.md             vendor-measured lines for current Claude models
    │   ├── agentic-prompts.md          phased builds and multi-window work
    │   ├── examples.md                 coverage, ordering, when examples hurt
    │   ├── self-and-subagents.md       using it on your own work, briefing agents
    │   └── evaluation.md               success criteria, edge cases, grading
    ├── scripts/
    │   ├── lint_prompt.py              mechanical anti-pattern check
    │   ├── lint_all.sh                 lints every file the skill ships
    │   └── build_system_prompt.py      flatten to one file for other platforms
    ├── hooks/
    │   ├── restate-brief.py            optional, see below
    │   ├── settings-snippet.json
    │   └── README.md
    ├── commands/prompt.md              slash command
    ├── agents/openai.yaml              display name and invocation policy for Codex
    └── evals/
        ├── 01-…/ to 10-…/              one case each: prompt.md and graders/
        ├── README.md                   both runners, grading rules
        └── run_evals.py                API runner, --self-test

    benchmark/
    ├── README.md                       method, results, and what the data does not support
    ├── tasks.md                        both task prompts and both rubric versions
    └── answers/                        all five responses as the judge saw them

Reference files load only when the task needs them, so the always-on cost is the
description alone.

<br>

## What the skill actually enforces

Two things it gets right that are easy to get wrong by hand.

**Multi-session work gets two prompts, not one.** A single prompt repeated per
session fails predictably: the first session tries to one-shot the whole thing
and runs out of context mid-feature, and a later session sees progress and
declares the job done. The initializer builds the environment, the worker takes
exactly one item per session and may only flip a status field.

**Verification means the real surface.** A green unit test and a successful curl
against a dev server say nothing about whether a user can use the feature.

<br>

## Using it on your own work

`references/self-and-subagents.md` covers the case where you are the one doing
the work rather than writing a prompt for someone else. The rule that matters is
about size, not about whether to think: for a single session, a written prompt
addressed to yourself costs a turn and gains nothing, so state the phases and
acceptance criteria in a paragraph and build. For work spanning sessions, the
written artifacts are the only state that survives, and they belong in the repo.

For subagent briefs it gives four required parts, the mapping from the agent's
model tier to the register of the brief, and one rule worth singling out: never
put your own conclusion in a review brief. "Check whether this is safe, I think
it is" gets you agreement, which destroys the independence you delegated for.

<br>

## Linting a prompt

    python scripts/lint_prompt.py myprompt.md
    python scripts/lint_prompt.py myprompt.md --class 2
    python scripts/lint_prompt.py myprompt.md --json

Catches the anti-patterns a regex can see: reasoning-reproduction instructions,
lines that try to dial thinking, forced tool calls, prefill patterns,
prompt-text JSON enforcement, roles asserting seniority or experience instead of
domain, vague quality words, undated model names, prohibition-heavy phrasing,
and sentinel conflicts, where one line permits `null` for a missing field and
another says a null breaks the consumer. It exits non-zero on errors, so it
drops into a pre-commit hook or CI.

A file can waive checks it discusses rather than commits:

    <!-- lint-disable: prefill, vague-quality -->

and a single line can waive everything with a trailing `lint-ignore`. For whole
files that are documentation about prompting rather than prompts, use `--docs`,
which disables the ten checks that fire on merely naming a pattern. The skill's
own reference files are linted that way; `SKILL.md` and the slash command are
linted normally, because they are instructions.

The model-name check is deliberately not part of `--docs`: reference
documentation is the first thing to go stale, so it stays live everywhere and is
satisfied by recording a date, not by an exemption.

    ./scripts/lint_all.sh

runs every prose file the skill ships in the mode that fits it, and validates
the JSON files structurally. Exit 0 means the whole package is clean, not
just one file.

Fenced code blocks are scanned in normal mode and stripped in `--docs` mode.
The reason is which text is the object under test: a prompt sent for review sits
inside a fence, while a fence inside documentation holds a quoted example of the
anti-pattern being explained. `--scan-code` and `--skip-code` override the
default either way.

It deliberately does not judge altitude, whether constraints carry their reasons,
or whether examples are anchoring creative work. Those need a model. Agentic
build prompts are exempt from the placeholder check, since they are parameterless
by design.

<br>

## Running the evals

`prompt-engineer/evals/` holds ten cases in the format `claude plugin eval`
reads: eight where the skill should fire and two where it must not. That runner
loads the skill the way a session does, so it tests triggering as well as
output, and it runs every case with the skill and again without it:

    claude plugin eval prompt-engineer --runs 1 --no-publish --model sonnet --judge-model opus
    claude plugin eval prompt-engineer --no-publish --model sonnet --judge-model opus

The first is a pilot that reports what the full run, three samples per case,
will cost. The number that matters is the difference between the two arms; a
suite score on its own describes the model, not the skill. The judge is a
different model from the one under test, because a model grading its own output
is measuring itself.

Without Claude Code, the same cases run through the API:

    export ANTHROPIC_API_KEY=...
    python prompt-engineer/evals/run_evals.py --runs 3
    python prompt-engineer/evals/run_evals.py --self-test   # offline, also runs in CI

It pins the effort setting, grades judgment criteria with a second model, and
skips the trigger checks, which only a harness can see, rather than pretending
to run them. Grading rules and the floor every case must meet are in
`prompt-engineer/evals/README.md`.

<br>

## Using it outside Claude

The skill *format* is the Agent Skills format: Claude Code, Claude.ai, the Agent
SDK, ChatGPT and Codex read it directly. The *content* is deliberately
cross-provider, with sections on OpenAI, Gemini, and open-weight conventions,
and model classes defined by capability signature rather than by vendor.

For a platform with no skill mechanism, flatten it into one system prompt:

    python scripts/build_system_prompt.py -o system-prompt.md
    python scripts/build_system_prompt.py --provider openai -o system-prompt.md
    python scripts/build_system_prompt.py --core -o system-prompt.md

The full build is roughly 21,600 tokens and the core alone roughly 4,500,
estimated for the current tree; both grow as the skill does, so regenerate rather
than trusting these numbers. The `--provider` flag drops reference *sections*
tagged for a different vendor. It does not rewrite `SKILL.md`, which carries no
section tags, so a few provider-scoped statements survive it, notably the
prefill entry in the anti-pattern list. Those name their scope inline rather
than asserting it generally, but a section-level filter is what this is, and
that is its limit. Every section in `delivery-mechanics.md` carries a
`[universal]`, `[anthropic]`, `[openai]`, `[google]`, or `[varies]` tag for
exactly this reason; that file moves fastest and is the one to distrust first
when something reads as out of date.

Both scripts are standard library only, Python 3.8 or later, no install step.

<br>

## Optional: the restate hook

`hooks/restate-brief.py` is a `UserPromptSubmit` hook for Claude Code. It exists
because a skill is *selected*, so it fires some of the time, and some things
should fire every time the condition holds.

When a request looks like a commission for multi-step work, it injects about 150
tokens asking for a short restatement first: the understood goal, the
assumptions the request did not specify, and the acceptance criteria. It asks
for the content and deliberately not for a length or a register, so whatever
response style is already in force keeps applying. That is the
cheapest possible place to catch a misread brief, and it is a fortieth of the
cost of writing a full prompt artifact.

It stays silent on questions, lookups, single edits, one-word replies, and
requests already long enough to be fully specified. The verb lists are heuristics
and are meant to be edited to match how you actually write. It exits zero on any
malformed input, because a hook that blocks a turn is worse than one that does
nothing.

It ships inside the skill directory, but neither the skill nor the plugin
registers it: a hook that runs on every prompt should be your decision, not a
side effect of installing something. Copy it from a clone of this repository to
`~/.claude/hooks/` and merge `settings-snippet.json` into your `settings.json`.
Check the payload field name against your Claude Code version; the script tries
four common variants.

<br>

## Scope and limits

The advice is distilled from published prompting guidance from Anthropic, OpenAI,
and Google, plus practical failure modes seen in real use. It is written in the
author's own words rather than copied.

Two honest caveats.

**Provider specifics are dated, and they go stale first.** `model-classes.md`
names no models and classifies by capability signature, so it survives
releases. The vendor-specific facts, error codes, defaults and parameters, live
in `delivery-mechanics.md`, each section tagged by provider and dated October
2026. Distrust that file first when something reads as out of date.

The **Class 3 guidance for small and open-weight models is the least
well-sourced** section. It is marked as such in the file. Treat it as a starting
point and rely on evals more heavily there.

<br>

## Contributing

Corrections to model behaviour claims are especially welcome, particularly with a
reproducible case. The most useful contribution is a prompt this skill handled
badly, along with what you expected instead.

Every change under `prompt-engineer/` needs a version bump in
`prompt-engineer/.claude-plugin/plugin.json`, because installed copies only
update when the version changes. CI fails a pull request that changes the
plugin without one. `claude plugin tag prompt-engineer` tags the release.

<br>

## License

MIT. See `LICENSE`.
