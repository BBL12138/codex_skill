# Conversation Inbox

Use this folder to collect project conversations and feedback that can later improve `answer-with-depth`.

## Folder Layout

- `raw/`: Paste or export original conversations here. These files are ignored by git by default.
- `processed-summaries/`: Put distilled summaries here after reviewing raw conversations. These files are also ignored by git by default.
- `templates/`: Reusable templates for capturing conversations and turning them into Skill update notes.

## Recommended Workflow

1. Save project conversations into `raw/`.
2. Ask Codex to read selected files and extract:
   - recurring user preferences
   - answer styles that feel smooth
   - answer styles that feel annoying or scattered
   - high-frequency question types
   - rules worth merging into the Skill
3. Write distilled notes into `processed-summaries/`.
4. Merge stable patterns into:
   - `../personalization/user-expression-profile.md`
   - `../personalization/skill-feedback-log.md`
   - `../answer-with-depth/SKILL.md`
   - `../platform-prompts/`

## Useful Command

```text
请阅读 conversation-inbox/raw 里的项目对话，把重复出现的偏好沉淀成长期规则，并更新我的 skill、个人表达档案和平台提示词。
```

## Privacy Note

Do not put passwords, tokens, private keys, payment details, or sensitive personal information into raw conversation files. Raw files are ignored by git here, but they still live on your local machine.
