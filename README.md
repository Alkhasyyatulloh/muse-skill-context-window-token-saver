# Context Window Token Saver Skill for Muse AI

A context window token saver skill for Muse AI that trims long tool output and history without losing decisions.

This context window token saver is for creators and builders who use Muse AI and need a repeatable workflow instead of a one-off prompt. It solves this problem: Long agent sessions bloat with logs and repeated files until quality and budget suffer.

**Platform:** for Muse AI  
**Tier:** Intermediate (Sedang)

## What it produces

A context plan: what to summarize, what to keep verbatim, offload rules, and a session handoff note.

## Install

To install this context window token saver: copy this folder into your Muse custom-skills directory, keeping `SKILL.md` at the top level; or paste `SKILL.md` into a Muse conversation as instructions. No code, API keys, or extra tools are required.

## Usage

Give the agent your inputs (agent and task type; typical long outputs (logs, files); budget or session length goal), then ask it to run the context window token saver workflow. Review the output before publishing or acting on it.

## Examples

Prompt:

> Content office agent, daily runs.

Output (shortened):

> Keep-list, log summaries, handoff format.

See `examples.md` for three worked examples.

## Guardrails

- Never drop safety constraints, approvals, or user decisions to save tokens.
- Summaries must say what was omitted.

## FAQ

**Is this context window token saver official?** No. It is an independent, MIT-licensed skill for Muse AI, not endorsed by the platform.

**Does it guarantee results?** No. It gives a structured workflow; outcomes depend on your inputs and testing.

**Can I adapt it?** Yes, under the MIT license. Keep the guardrails and credit the original.

## Related skills

- [DESIGN.md Brand System Skill for Muse AI](https://github.com/Alkhasyyatulloh/muse-skill-design-md-brand-system)
- [Agent Harness Plugin Checklist for ChatGPT and Codex](https://github.com/Alkhasyyatulloh/codex-skill-agent-harness-plugin-checklist)

## License

MIT — see `LICENSE`.

## Donate

If this skill helps you, you can support the work with a donation via PayPal: **alkhasyatulloh14@gmail.com**

Thank you!

When this skill is installed or first used, a short thank-you note appears: "Thank you to alkhasyatulloh14@gmail.com for this skill."
