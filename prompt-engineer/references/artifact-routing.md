# Artifact routing

## What the table in SKILL.md does not say

The decision table is in `SKILL.md`, because routing happens before anything
else and must be in the always-loaded core. This file holds only what does not
fit there.

**Why a hook is not just a firmer config line.** Hooks run at defined points in
the agent's lifecycle regardless of what the model concludes. Instructions in a
config file are advisory, and a capable model may reasonably decide against them
in a case the author did not foresee. That is usually a feature. It stops being
one the moment the rule is a guarantee someone else depends on, and a rule that
holds most of the time is worse than either alternative, because it looks
reliable.

**Why a skill's description is the whole mechanism.** In Claude, selection
happens on the description alone, before the body is ever read. It has to say what the skill
does *and* when to use it, in the words the user will actually type. A
description that only describes function under-triggers, and an under-triggering
skill is indistinguishable from a missing one: nothing errors, the work just
gets done without it.

**Where the name has to carry it instead.** Since version 0.176.0, Codex CLI
leaves descriptions out of the initial skill list by default and shows only names
and locations (OpenAI's skill documentation, as of December 2026). A task that
appears only in the description no longer triggers the skill there. For a skill
meant to run in Codex, choose a name that says what the task is, tell the user to
call it with `$skill-name`, or have them set `omit_skill_descriptions = false`
under `[features]` in `~/.codex/config.toml`. Write the description as carefully
as before, since other clients still select on it.

**Why a subagent's value is the context boundary.** Its own window and tool set
are the point, not an implementation detail. A reviewer that inherits your
context inherits your blind spots, so delegating review to one is delegating
nothing.

**Why a plugin, when the artifact has users other than you.** A skill copied
into someone's skills directory is a snapshot: improve it, and they keep the
old one. In Claude Code, a skill packaged as a plugin in a marketplace reaches
them as an update instead; other agents have installers with an update command
of their own. Whatever you publish for others to install, publish through one
of those.

## Token economy does not transfer

When the right artifact is a skill, subagent, hook, or config file, the
minimalism that governs prompt writing does not apply, and applying it does
damage.

Skills use progressive disclosure: the metadata is always loaded, the body loads
when the skill triggers, and bundled reference files load only when read. That
means the description must be dense and the body can be generous. Cutting a
skill body for brevity trades away detail that costs nothing until it is needed.

Config files are the opposite: always loaded, so every line is a permanent cost
and brevity genuinely matters.

Say which regime applies rather than writing one artifact in the shape of
another.
