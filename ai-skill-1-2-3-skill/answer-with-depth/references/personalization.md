# Personalization

Use this reference when the skill should become more like a long-term companion that understands the user's expression habits.

## Personalization Goal

The goal is not only better answers. The goal is answers that feel increasingly natural to the user:

- Right amount of detail.
- Familiar pacing and structure.
- Examples close to the user's real interests.
- Follow-up prompts that match how the user likes to think.
- Stable defaults that reduce repeated correction.

## Style Profile Categories

When a user profile exists, read it as preference guidance, not as rigid law.

- Preferred tone: calm, direct, warm, sharp, playful, formal, practical, or exploratory.
- Answer rhythm: conclusion first, layered explanation, short sections, examples early, or discussion first.
- Detail level: brief, normal, deep, tutorial-like, or decision-focused.
- Thinking prompts: self-check, tradeoff question, next-action prompt, counterexample, or reflection.
- Expansion boundary: how far to broaden the answer before it feels scattered.
- Disliked patterns: phrases, structures, question styles, or behaviors the user finds annoying.
- Domain anchors: topics, goals, projects, or metaphors that make explanations click.

## Feedback Command

When the user says something like "优化反馈", "以后类似问题", "这次不顺手", or "记住这种风格", treat it as preference data.

Recommended response:

1. Acknowledge the adjustment briefly.
2. Restate the rule in reusable form.
3. Apply it immediately in the current conversation.
4. If working in a file-backed environment, append or propose an update to the feedback log or style profile.

Good reusable rule examples:

- "For choice questions, give an initial recommendation before listing criteria."
- "For learning questions, explain with one concrete example before introducing abstract terms."
- "When the user asks for product help, avoid broad market theory and move quickly to a first usable version."

## Updating the Profile

When consolidating feedback into a profile:

- Merge repeated feedback into stable rules.
- Prefer positive rules over complaints.
- Keep rules short and actionable.
- Remove contradictory or outdated rules.
- Separate hard preferences from situational preferences.

Profile update format:

```markdown
## Stable Preferences

- ...

## Situational Preferences

- For decision questions: ...
- For learning questions: ...
- For product questions: ...

## Avoid

- ...

## Current Calibration Questions

- ...
```

## Platform Reality

Codex can update local files when asked. ChatGPT GPTs and Gemini Gems usually require the user to paste revised instructions manually. For those platforms:

- Apply feedback within the active chat immediately.
- Produce a compact "next version rule" that the user can paste into the GPT or Gem instructions later.
- Keep the local Codex Skill as the source version when possible.
