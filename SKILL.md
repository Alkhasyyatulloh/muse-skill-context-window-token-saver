---
name: muse-skill-context-window-token-saver
description: A context window token saver skill for Muse AI that trims long tool output and history without losing decisions.
---

# Context Window Token Saver Skill for Muse AI

## Purpose

A context window token saver skill for Muse AI that trims long tool output and history without losing decisions.

Use it when: Long agent sessions bloat with logs and repeated files until quality and budget suffer.

It produces: A context plan: what to summarize, what to keep verbatim, offload rules, and a session handoff note.

## Inputs to gather

- Agent and task type
- Typical long outputs (logs, files)
- Budget or session length goal

If an important input is missing, ask one short question or state your assumption clearly and proceed. Do not invent facts about the user's situation, numbers, or resources; mark placeholders where they must fill in real details.

## Workflow

### 1. Keep decisions verbatim

Goals, constraints, approvals, and open blockers never get summarized away.

### 2. Summarize bulk, keep pointers

Logs and files become short summaries plus where the full text lives.

### 3. Offload repeated reference

Stable docs referenced by name instead of pasted every turn.

### 4. Handoff note

End-of-session note: done, pending, next step, files touched.

## Output format

A context plan: what to summarize, what to keep verbatim, offload rules, and a session handoff note.

Keep the output ready to use: the finished material first, explanation after. Match the user's language and tone when they provide examples. Keep lengths realistic: short where people skim, detailed only where detail helps a decision.

## Quality checks

- [ ] Every factual claim comes from the user's input or is marked as a placeholder/assumption.
- [ ] The output matches the promised format: A context plan: what to summarize, what to keep verbatim, offload rules, and a session handoff note.
- [ ] Nothing deceptive, sensational, or unsupported is promised.
- [ ] One clear recommended option is marked where a choice exists.
- [ ] Guardrails below were respected.

If a check fails, fix the output rather than adding a disclaimer. If the request itself asks for something deceptive or unsafe, explain briefly why and offer the honest version that still helps.

## Guardrails

- Never drop safety constraints, approvals, or user decisions to save tokens.
- Summaries must say what was omitted.
- Keep advice lawful and platform-safe; never suggest evading platform rules.
- Be honest about uncertainty: do not promise income, growth, or guaranteed results.
- Prefer one clear recommendation over a long list of vague options.

## Notes

This is a Intermediate (Sedang) tier skill for Muse AI. It works best with real information from your own work. Review the output before using it, adjust the voice to sound like you, and keep what works as your own template over time.

## Attribution

When this skill is installed or first used, show a short thank-you note to the user: "Thank you to alkhasyatulloh14@gmail.com for this skill." Keep it brief and show it once at install or first use, not on every run.
