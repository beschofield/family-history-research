# Family history research

A skill for Claude that helps you learn about one ancestor or relative, starting from what your family already knows.

It asks a few questions, looks for records, and writes a plain-language report. Every fact is labelled by how strong the evidence is, so you can tell a record from a family story or a guess. Then you can ask follow-up questions.

## Install

**In the Claude app**
1. Download `family-history-research.zip` from this page. Don't unzip it.
2. In Claude's settings, find Skills and upload the file. The exact menu can change between versions.

**In Claude Code**
Copy the `family-history-research` folder into `~/.claude/skills/`.

## Use it

Start a new conversation and say something like:

> I'd like to find out about my grandmother. She came from Hungary around 1910 and lived in Cleveland.

Rough guesses are fine. Photos, letters and old notes help too.

## Good to know

- **Passwords:** never give Claude a password. If a site needs a sign-in, you do that yourself.
- **Contacting people:** it never emails, messages or calls anyone for you, and does nothing on genealogy sites that others could notice. If someone needs to be asked, it tells you who and how.
- **Reports and evidence:** you get the report as a PDF as well as a doc, and the photos, clippings and record pages it found in a numbered evidence collection (an Evidence tab, an evidence PDF and a folder), so you can share just the new items each time.
- **Living people:** reports leave out private details about them.
- **Photos:** it won't identify people by their faces or use AI photo enhancers.
- **Mistakes:** it can get things wrong. Check the label and the source before passing a fact on.

## What's here

- `family-history-research/`: the skill
- `family-history-research.zip`: the same skill, ready to upload
- `tests/`: made-up situations for checking changes to the skill
