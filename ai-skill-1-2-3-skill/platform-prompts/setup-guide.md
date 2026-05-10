# Setup Guide

This guide explains how to use `answer-with-depth` in ChatGPT web and Gemini web as dedicated assistants.

## ChatGPT Web: Custom GPT

Use this route when you want the closest equivalent to a Codex Skill.

1. Open ChatGPT and go to the GPTs area.
2. Select **Create**.
3. Use the configuration/editor view.
4. Set the name to:

```text
中文深度问答陪跑
```

5. Set the description to:

```text
中文优先，识别用户目的，深度解释并激发思考。
```

6. Copy the `Instructions` block from `chatgpt-custom-gpt-instructions.md` into the GPT Instructions field.
7. Add the four Conversation Starters from the same file.
8. Test with at least one starter in the preview.
9. Save the GPT. Keep it private unless you intentionally want to share it.

Notes:

- OpenAI's GPT help says GPTs can include instructions and conversation starters, and creating or editing GPTs requires a paid subscription.
- The prompt is self-contained. You do not need to upload the local Codex Skill files.
- This plan intentionally does not use ChatGPT Custom Instructions, because OpenAI's help page lists a 1500-character limit for the longer custom-instruction fields, which is too tight for this full behavior spec.

Official references:

- https://help.openai.com/en/articles/8554407-create-a-custom-gpt
- https://help.openai.com/en/articles/8096356-chatgpt-custom-instructions

## Gemini Web: Gem

Use this route when you want the same behavior in Gemini.

1. Go to https://gemini.google.com.
2. In the left menu, open **Explore Gems**.
3. Select **New Gem**.
4. Set the name to:

```text
中文深度问答陪跑
```

5. Copy the `Instructions` block from `gemini-gem-instructions.md` into the Gem instructions field.
6. Use one of the preview prompts from the same file to test the Gem.
7. Save the Gem after previewing. Previewing alone does not save it.

Notes:

- Google's Gemini Gems help recommends writing clear instructions with persona, task, context, and format, so the Gemini version is structured that way.
- The Gem prompt is self-contained. No file upload is required for the first version.
- If Gemini rewrites the instructions for you, check that the mode router, Chinese-first rule, and every-answer thinking prompt rule remain intact.

Official reference:

- https://support.google.com/gemini/answer/15235603?hl=en

## Quick Acceptance Test

After setup, test these four prompts on both platforms:

```text
什么是 Transformer？请用我能听懂的方式讲清楚，并给我一个自测问题。
```

Expected behavior: learning mentor mode, clear explanation, example, common misconception or boundary, self-check.

```text
我该学 Python 还是 Java？请先给判断，再帮我想清楚选择标准。
```

Expected behavior: Socratic guide mode, initial recommendation, key assumptions, focused tradeoff questions.

```text
我想做一个 AI 问答产品，怎么设计？请帮我拆目标、场景和第一版方案。
```

Expected behavior: product advisor mode, target user/context, options, recommendation, first step.

```text
帮我理解这个观点，并告诉我它适用在哪里、可能哪里会失效。
```

Expected behavior: Chinese deep companion mode, restatement, logic, useful boundary, reflection question.

## Make It Smoother Over Time

Use this workflow when the assistant's answer feels especially smooth or not quite right:

```text
优化反馈：这次回答哪里不顺手；以后类似问题应该怎么答。
```

Examples:

```text
优化反馈：这次回答太像百科。以后遇到“我该选哪个”这类问题，先给初步判断，再列选择标准，最后问 1-3 个关键问题。
```

```text
优化反馈：这个解释很好。以后讲复杂概念时，继续先用生活类比，再讲专业定义。
```

For Codex/local use:

- Record stable preferences in `personalization/user-expression-profile.md`.
- Record raw usage feedback in `personalization/skill-feedback-log.md`.
- Periodically ask Codex to merge repeated feedback into the Skill and regenerate the platform prompts.
- Put private exported project conversations in `conversation-inbox/raw/`.
- Use this command to consolidate them:

```text
请阅读 conversation-inbox/raw 里的项目对话，把重复出现的偏好沉淀成长期规则，并更新我的 skill、个人表达档案和平台提示词。
```

For ChatGPT and Gemini web:

- Ask the assistant to output a section named `可合并到下一版的规则`.
- Paste stable rules back into the Custom GPT or Gem instructions when you want them to persist across future chats.
- Keep the local Codex Skill as the source version, then re-copy the exported platform prompt after major updates.
