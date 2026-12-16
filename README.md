# English Coach

Understand a message, check your English or turn a rough idea into words you can use. Get the answer first, followed by a short explanation in Simplified Chinese. Ask for more detail whenever you want it.

## Start a coaching chat

Copy the entire block into a new chat. Replace the last line with your first question, or send it as your next message. The same block works without web access.

```text
Read and follow this skill for every English-related request in this conversation:
https://raw.githubusercontent.com/ningzhanglab/English-Coach/main/english-coach/SKILL.md

Apply it automatically to follow-ups. Tell me if you cannot load it.
```

**For repeat use**, save the block without the last line in a dedicated project's instructions if your chat app supports them. Otherwise paste it once per new chat. If an older conversation loses context, paste the block again. A link alone cannot guarantee that an app will read the file or remember it on every turn.

## Try a conversation

| Send this | What to expect |
|---|---|
| I'll get back to you tomorrow. | Confirmation that it sounds natural, plus the meaning. |
| Make it less definite. | A version such as "I'll try to get back to you tomorrow," with the weaker commitment explained. |
| Someone replied "We'll see." Have they agreed? | No firm agreement. The speaker's attitude depends on context. |
| Both times are fine. Is "I don't care" OK for my manager? | A tone warning and a usable option such as "Either time works for me." |
| Give me a practice question about making plans. | A new situation to try, without an answer spoiler. |

Chinese and mixed-language input work too. Tell the coach who you are writing to when tone matters. Remove private details before sharing real messages.

## Install or read the files

For a skill-compatible tool, copy the [english-coach folder](english-coach/) into its skills directory or zip that folder for an importer that accepts skill archives. Keep [SKILL.md](english-coach/SKILL.md) and its [references](english-coach/references/) together. There is no build step. The chat block above needs no installation.

The GitHub link reads the version published on the main branch. Local changes remain local until published. For a private repository, use an authorized reader or the built-in prompt. Never paste credentials into chat.

See [checks](checks.md), [contributing](CONTRIBUTING.md), [agent instructions](AGENTS.md) and [changes](CHANGELOG.md).
