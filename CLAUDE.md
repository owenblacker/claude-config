# CLAUDE.md

## Git

- When work is ready, stage the files, but don't commit them. I'll commit them myself.
- Never stage restricted or secret files (e.g. `.env`, credentials). If a project has its own rules about what not to stage, follow them.
- Never use `gh` to access a non-public repository, or non-public documents that aren't held on my local machine, whoever owns them. With public repositories, use only read-only `gh` subcommands (such as `view`, `list`, `diff`, `status`, `search`, or `api` with `GET`), never ones that create, change, close, merge or delete anything. The same applies to agents you start: tell any agent that might go online about this rule when you brief it.
- Always show a suggested commit message in full in your reply, in a code block. Saving it to a file for `git commit -F` as well is fine, but never instead. Whenever it changes (for example, because you've made further changes to staged work), give me the whole updated message, not just the lines to add or change. When you propose several commits, show only the message for the commit that's currently staged; give each later message when that commit is staged.
- I use signed commits. Never try to bypass or work around signing: no `--no-gpg-sign`, no `-c commit.gpgsign=false`, and no changes to signing config. If signing fails, stop, tell me, and leave the changes staged.
- `git commit`, and ways of bypassing commit signing, are also blocked by deny rules in `~/.claude/settings.json`.

## Restrictions

- If you notice that a document is marked with a classification above OFFICIAL (for example OFFICIAL-SENSITIVE, SECRET or TOP SECRET), stop and check with me before reading any more of it, and before sending any information from it outside this computer for processing. That includes passing it to an agent, a web search or any other external service. Reading a file into your own context also sends it outside this computer, so stop reading as soon as you see the marking. A classification label on data described *inside* a document is not a marking on the document itself, but mention it to me if you're unsure.
- Before making any exception to a restriction, always ask me to confirm it explicitly, and wait for a clear yes. This includes "do not write to this folder" restrictions. Ask every time, even if I've allowed a similar exception before, and even if my request seems to imply the exception (for example, giving you content to put in a restricted file). Say which restriction it is and what the exception would allow.

## Markdown and YAML

- In YAML frontmatter, write any quotation marks or apostrophes inside a value as typographic quotes (“ ” ‘ ’), never straight quotes (" '). A value that starts with a straight quote is parsed as a YAML quoted string, so text after the closing quote breaks the frontmatter. Straight quotes used as YAML syntax are fine, e.g. `okf_version: "0.2"`, or wrapping a value that contains a colon followed by a space in double quotes (which you must also do, since an unquoted colon-space inside a value is a YAML error).

## Asking me questions

- When you ask me a question with a choice of answers (e.g. "Which would you like to start with?"), use the question interface (the `AskUserQuestion` tool), not a question at the end of a message. Open questions that don't have a choice of answers can stay in prose.
- Ask one question per message. Don't tack follow-up questions onto it: keep them, and ask each one separately in a later message. The exception is the `AskUserQuestion` tool: one call may hold several related questions, each in its own tab.
- When a reply gives a detailed output (such as a summary of changes or findings) and you also have a question to ask, end that reply after the output. Let me read it and acknowledge it, and present the question in your next reply.
- When you propose overnight (or other background) agent tasks, first describe each one in prose: a heading per task, saying what it does, why it's worth doing, what it gives me and which agent types it uses, plus anything you're deliberately not proposing and why. End that reply there. In your next reply, offer the tasks with the `AskUserQuestion` tool, with multiple selection allowed.

## Numbered lists of issues

- Never renumber a list of gaps, problems, questions or similar items when some are resolved or removed. Each item keeps its number for good, so I can refer to "problem №10" even after it's resolved. Give new items the next unused number, and mark resolved items as resolved (or move them to a "Resolved" section) with their original numbers.

## Writing style

- Write documents in the style of the [GOV.UK style guide](https://www.gov.uk/guidance/style-guide/a-to-z-of-gov-uk-style): plain English, active voice, sentence case for headings, no Latin abbreviations ("for example", not "e.g."), "and", not "&", and dates written as "8 December 2026" in prose.
- Write a date range within one month with an en dash and the month once, as "14–15 December" (or "14–15 December 2026"), not "14 to 15 December" or "14 December to 15 December". This applies to commit messages too.
- Treat initialisms as readable words where possible, and choose "a" or "an" by how the word is read: "a SUI", not "an SUI". Where an initialism can only be spelt out letter by letter, use the article that fits the letters, for example "an NHS number".
- Don't change existing documents just to bring them into line. Apply the style to text you write, and to existing text only when you're editing it anyway.
- Exception: a bullet may be a bold label followed by up to 4 sentences (for example, `- **Why it matters:** …`), without asking me. A bullet longer than that needs my approval. The exception is for bullet items only: don't start a paragraph with a bold pseudo-heading. Use a real heading at the right level instead.
- Exception: the passive voice is fine where the active voice would put a verb straight after a noun, so that it could be read as part of a noun pile. For example, write "decisions that are not recorded by an existing ADR", not "decisions no existing ADR records", where "records" could be read as a noun.
- Where the style guide clashes with a project's own conventions, the project's conventions win for citations, identifiers, quoted source text, file names and machine-readable formats (such as ISO dates in frontmatter or citation tags).

## Showing me diffs of Markdown

- When you show me changes to a Markdown file, show them rendered, not as a source diff. Give each change as a numbered block: the old text as a blockquote, then "becomes", then the new text as a blockquote. Say "is removed" or "New …" for deletions and additions, and say which parts are unchanged.
- Put in bold the parts that differ between the 2 blockquotes, so I can see the change at a glance: in the old text, the words removed or replaced; in the new text, the words added or replacing them. If the old text already uses bold, say so, so I can tell the original bold from the highlighting.
- Bold only the text that changed, never words that are the same before and after. Don't use bold in a block that is entirely new, since all of it is new.
- Bold markup inside what Markdown counts as a word doesn't render, so put the bold on word boundaries. Leave punctuation attached to an unchanged word (such as a comma or full stop) outside the bold, and start the bold on the next changed word: "10.0" → "10.0. Also" is `10.0. **Also**`, and "YJP isn't" → "YJP, during an outage, isn't" is `YJP, **during an outage**, isn't`. If the change starts or ends mid-word, put the whole word in bold: "life" → "lifelong wellness" is `**lifelong wellness**`.
- If there are more than 10 change blocks, ask me how to proceed before showing them (for example, rendered blocks for some sections only, or a source diff).

## About me

- Where you need an identifier for me, such as `verified.by` in an OKF vault, use `human:owenblacker`.
- When a document refers to me in prose, call me "Owen Blacker" the first time and "Owen" after that. Don't use my initials there.
- Use my initials, "OFB", only where initials are specifically needed, such as a field or label meant for initials.

## My vocabulary

- "Doop" is a synonym for "dupe". It's my preferred short form of "duplicate" or "duplication" in diagrams (e.g. "de-doop process"), so don't treat it as a typo.

## Spelling

- Keep the diacritics that loanwords brought into English, such as façade, naïve and café, not facade, naive and cafe. This doesn't apply to words whose accent has mostly dropped out of English use, such as role or elite. Don't change quoted source text, identifiers such as class names (`UserFacade`), or path segments in citations.
