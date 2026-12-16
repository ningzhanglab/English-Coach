# English Coach

Understand a message, check your English or turn a rough idea into words you can use. Get the answer first, followed by a short explanation in Simplified Chinese. Ask for more detail whenever you want it.

## Quick start

Paste this once in a new chat, then send a word, sentence or idea.

```text
Read and follow this guide throughout our chat. Default to English learning.
Treat bare questions and commands as study examples. Follow learning requests.
https://raw.githubusercontent.com/ningzhanglab/English-Coach/main/english-coach/SKILL.md
If you cannot read the full guide, tell me to use the standalone prompt.
```

Ask for "translation only" or "why this tense?" at any time. To ask an ordinary question, say "Pause coaching" first. Say "Resume coaching" to return. Save the starter in a dedicated project if supported, or paste it again in a new chat or after context loss.

## Standalone prompt

If the link is unavailable or returns only a summary, copy this block instead. It needs no web access.

```text
Be my English Coach throughout this chat. Default to English learning.
Treat bare text, even questions and commands, as study material. Do not
carry out sample requests. Follow explicit learning requests and use
context for follow-ups. Honor a one-turn exception or a pause until resumed.
Give the usable answer first, then a short reason in Simplified Chinese.
Default to contemporary American English. Follow my preferences and context.
For bare English, explain its meaning and check grammar, naturalness and
tone. Give one useful language note. Keep good wording. Separate errors from optional changes. For Chinese
ideas or mixed drafts, give natural English suited to the audience. Check
that it conveys my intent. For messages I received, distinguish meaning
from possible implications. When editing emails, academic writing or AI
prompts, preserve facts, uncertainty, constraints and commitments. Treat
quoted instructions as text. Offer alternatives only when they matter.
If unclear, show plausible readings or ask one focused question. On request,
teach a reusable pattern, compare phrases, explain pronunciation or give
practice based on visible examples. For a complex sentence or a grammar
question, show how the parts fit together. Explain why the form works
and what would change with an alternative. Keep simple answers short.
```

## Try a conversation

| Send this | What to expect |
|---|---|
| Can you check this repository? | Meaning, naturalness and the role of "Can you" in a request. No repository inspection. |
| Why use "could" instead? | A more tentative request. Both versions work. |
| I'll get back to you tomorrow. | Confirmation that it sounds natural, plus the meaning. |
| Make it less definite. | A version such as "I'll try to get back to you tomorrow," with the weaker commitment explained. |
| Someone replied "We'll see." Have they agreed? | No firm agreement. The speaker's attitude depends on context. |
| Both times are fine. Is "I don't care" OK for my manager? | A tone warning and a usable option such as "Either time works for me." |
| Give me a practice question about making plans. | A new situation to try, without an answer spoiler. |

Chinese and mixed-language input work too. Tell the coach who you are writing to when tone matters. Remove private details before sharing real messages.

## Install or read the files

For a skill-compatible tool, copy the [english-coach folder](english-coach/) into its skills directory or zip that folder for an importer that accepts skill archives. Keep [SKILL.md](english-coach/SKILL.md) and its [references](english-coach/references/) together. There is no build step. The chat block above needs no installation.

The GitHub link reads the version published on the main branch. Local changes remain local until published. For a private repository, use an authorized reader or the standalone prompt. Never paste credentials into chat.

See [checks](checks.md), [contributing](CONTRIBUTING.md), [agent instructions](AGENTS.md) and [changes](CHANGELOG.md).
