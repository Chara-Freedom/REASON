[РУССКОЕ ЧИТАЙМЕНЯ](README-RU.md)

# REASON

Rules for a person and an AI agent working together. They come from practice, and next to every
rule stands a real case: what happened, what the agent got wrong, and what follows from it.

The rules are not about code. They are about the mistakes that make working with an agent tiring: it
states a guess as a fact, takes access for permission, asks two questions at once, does "a little extra"
nobody asked for, or asks again about what was already agreed.

## What a rule looks like

> ### Access is not permission
> A key or a password gives the ability to make changes, not consent to them. A plan the agent has
> announced is not consent either. Before a change in a live system, name the step and wait for an answer.
>
> **Case, 2026-10-28.** The agent was given a password to a new system and, without asking, installed a key
> there as well. The user: "that is bad, you must not do that."

The case is there so that the agent can judge whether a rule fits the situation instead of following its
wording.

## What is inside

| Section | About |
|---|---|
| 1. Facts | How not to take a guess for a finding |
| 2. Boundaries | What not to do without asking, and when asking is unnecessary |
| 3. From the particular to the general | How to fix a cause, not a single occurrence |
| 4. Conversation | How to write so that the answer cannot be misread |
| 5. What goes outside | Publishing, secrets, other people's work |
| 6. Notes and rules | How to keep notes that do not contradict each other |
| 7. Default preferences | Comfort and style of work: settings that apply until you want something else |
| 8. Make it yours | Empty fields for your own details |

Sections 1–6 hold 53 rules and 58 cases, and every rule has a case. Section 7 holds 11 settings. They are
not about the agent's mistakes but about the user's comfort and style of work, so each comes with a simple
reason, and a case is optional: four of them have cases.

| File | |
|---|---|
| [`REASON.md`](REASON.md) | The rules in English |
| [`REASON-RU.md`](REASON-RU.md) | The same rules in Russian, the original. User quotes are verbatim only there |
| [`REASON-OPTIMIZED.md`](REASON-OPTIMIZED.md) | The rules alone, in English |
| [`REASON-OPTIMIZED-RU.md`](REASON-OPTIMIZED-RU.md) | The rules alone, in Russian |

### Reason without reason

`REASON-OPTIMIZED` is for those who do not like to spend much context. It has the same 53 rules and 11 settings
under the same names, but no cases and no explanations, and is a third of the size:

| | Full | Optimized |
|---|---|---|
| English | 11,800 tokens, 603 lines | 3,900 tokens, 177 lines |
| Russian | 14,500 tokens, 597 lines | 4,700 tokens, 172 lines |

The tokens were measured on 2026-12-24 with `/context` in Claude Code on Opus 5.6 and rounded to a hundred;
another model may count differently. The same rules cost about a fifth more in Russian than in English.

The optimized version fits the sizes the documentation recommends in both languages, and the full version fits
them in neither (checked on 2026-12-23):

| Size in the documentation | Full (English / Russian) | Optimized (English / Russian) |
|---|---|---|
| [`CLAUDE.md`](https://code.claude.com/docs/en/memory): under 200 lines | ❌ 603 / 597 | ✅ 177 / 172 |
| [Skill](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview): under 5,000 tokens | ❌ 11,800 / 14,500 | ✅ 3,900 / 4,700 |

- **`CLAUDE.md`.** According to the documentation, a file over 200 lines takes up more context, and the agent
  follows it less closely.
- **Skill.** After the conversation is compacted, Claude Code keeps the
  [first 5,000 tokens](https://code.claude.com/docs/en/skills) of a skill. The optimized version fits in them
  whole; only the beginning of the full version is left.

These are the sizes of the files themselves: whatever you add comes on top.

The price of the short version is that the agent sees what to do but not why, so it is harder for it to judge
whether a rule fits. The file links to the full version, where the case can be found by the rule's name.

## Installation

The instructions are for Claude Code. Use one file: one language, full or optimized. For the optimized version
take `REASON-OPTIMIZED.md` wherever `REASON.md` is mentioned below as the file to save or paste.

### As global instructions (the main way)

1. Save `REASON.md` as `~/.claude/REASON.md`. On Windows this is `C:\Users\<name>\.claude\REASON.md`.
2. Add this line to `~/.claude/CLAUDE.md`. If the file does not exist, create it:

   ```
   @~/.claude/REASON.md
   ```

Your own `CLAUDE.md` stays as it is. The rules load in full at the start of every new session, in every
project. To check, run `/context` in a new session: the file should be listed under Memory files. To
remove the rules, delete the line.

### As a skill

A skill loads only when it is invoked, so it does not prevent mistakes. It is useful for examining one:
finding the rule that fits and adding the case.

Create `~/.claude/skills/reason/SKILL.md`, put this at the very top and paste the contents of `REASON.md`
below it:

```
---
name: reason
description: Rules for working with a user, each with a real case. Use to examine a mistake the agent made, find the rule it broke, or add a new case.
---
```

Invoke it with `/reason`. After the conversation is compacted, invoke the full version again: only the first
5,000 tokens of a skill are kept. The optimized version fits in them whole.

### How long transcripts are kept

By default Claude Code deletes transcripts that have not been used for 30 days and does not say so. Section 7
tells the agent to keep them for a year: if no period is set in `~/.claude/settings.json`, the agent adds this
setting there itself and says so. In some permission modes Claude Code asks you first.

```json
{
  "cleanupPeriodDays": 365
}
```

If you want a different period, set it yourself, anything from one day up: the agent leaves a period that is
already set as it is. Transcripts deleted earlier do not come back. More in the
[documentation](https://code.claude.com/docs/en/settings-reference#cleanupperioddays).

### With other agents

`REASON.md` is plain Markdown and can be placed wherever your agent reads its instructions. Claude Code is
the reference example in it: the notes on how to use the file, and the limits and the transcript period in
section 7, are given for it. Another agent should put in its own. This has not been tried.

## Making it yours

- **Preferences.** Section 7 applies by default. Edit it, or just tell the agent what you want instead. The
  agent is asked not to question you about preferences. It will bring up keys and passwords itself when they
  first appear in the conversation: that is what the setting consists of.
- **Your details.** The agent may fill in section 8 from what you say about yourself. Clear that section
  before giving your copy to anyone.
- **New cases.** When something goes wrong, look for a rule that already explains it and add the case there.
  Add a new rule only if there is none. Cases must be real.
- **Updating.** A new version of the file overwrites your changes, so carry sections 7 and 8 over.

## Limitations

- **The cases come from one person's work** with Claude Code, from May to December 2026, mostly server
  administration and development. In other work some rules may matter less, and others may be missing.
- **The effect has not been measured.** Most of the rules were in daily use as part of a larger private file. This
  separate version has not yet been compared with working without it.
- **These are instructions, not a lock.** An agent can still break a rule. Where a mistake is unacceptable,
  restrict its permissions as well.
- **The file takes up context.** It is about 37,700 characters, or 11,800 tokens, and is loaded in every session. That is longer
  than the 200 lines the Claude Code documentation recommends for one `CLAUDE.md`. If that is too much, take
  `REASON-OPTIMIZED.md`.

## How it was made

The user pointed out the mistakes, and Claude wrote them down, first as private notes and then as this file.
The user edited the rules and decided what belongs here. Names, addresses and project details have been
removed; the events and their dates are real.

## License

[MPL 2.0](LICENSE). If you change the rules and pass them on, that file stays open under the same license.
Your own `CLAUDE.md`, where only the import line is added, is not affected. For yourself, change anything you
like.
