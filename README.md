# humanizer-glooboo

An agent skill that rewrites AI-sounding text so it reads like a person wrote it, without changing what it says. It works in Claude Code, Codex, Gemini CLI, Copilot, Windsurf, and any other agent that supports skills. It handles English and Persian, and can edit a whole file or a pasted paragraph.

The skill starts from [blader/humanizer](https://github.com/blader/humanizer) 4.0.0 (MIT) and keeps its full 26-pattern list, workflow, voice matching, and file mode. On top of that it adds ten patterns from Wikipedia's [Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing): leaked Markdown, unfilled placeholders, identity reported by a record, corrective-framing disclaimers, inflated consensus, titles treated as proper nouns, author notes left in the text, concession-then-inflation, claims that a subject shaped a debate, and sources that cannot resolve.

## Install

One line, any agent that supports skills:

```bash
npx skills add MyNameIsGlooboo/humanizer-glooboo --global --agent '*'
```

For one agent only, replace `'*'` with `claude-code`, `codex`, `gemini-cli`, or `github-copilot`.

If your agent does not support the skills CLI, paste this prompt into it instead:

```text
Install the skill from https://github.com/MyNameIsGlooboo/humanizer-glooboo: fetch SKILL.md and the references/ folder, then place them in your global skills folder as humanizer-glooboo.
```

Manual install: copy this folder to `~/.claude/skills/humanizer-glooboo` (Claude Code) or your agent's skills directory.

## Use

```text
/humanizer-glooboo

[paste your text]
```

Or in plain language: "Humanize this text", "Make this sound less like a chatbot", "Edit the prose in docs/launch-post.md".

With a voice sample, the rewrite follows your rhythm and word choice:

```text
Here is a sample of my writing:
[paste 2-3 paragraphs]

Now humanize this text:
[paste AI text]
```

## What it will and will not do

It removes staging, inflated claims, stock AI words, forced triads, decorative formatting, and leaked chat text. It keeps every fact, number, caveat, quotation, and source. It does not invent details to fill gaps, and it does not promise a human origin or a detector score. Where a claim has no source, it flags the claim rather than inventing support.

## Files

- `SKILL.md` — the skill itself: workflow and patterns 1 to 36.
- `references/editorial-guide.md` — cross-checks, genre notes, and Persian examples.
- `tests/manual-cases.md` — prompts for checking the skill by hand.
- `LICENSE` — MIT, from blader/humanizer.

## Credits

Parts of this skill are adapted from [blader/humanizer](https://github.com/blader/humanizer) by Siqi Chen, MIT licensed; see `LICENSE`. The pattern list comes from Wikipedia's ["Signs of AI writing"](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing), maintained by WikiProject AI Cleanup.

## License

MIT. See `LICENSE`.
