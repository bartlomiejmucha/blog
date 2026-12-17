---
name: write-post
description: Write a new article for the "Hello Programming World" Jekyll blog (bartlomiejmucha.com) in the author's voice and with the repo's conventions - front matter, tags, tag pages, images, headings, commit message. Use when the user asks to write, draft, add or publish a blog post/article (also in Polish - "napisz artykuł", "nowy post", "wpis na bloga"), or to revise an existing post.
---

# Writing a post for this blog

The blog is a Jekyll site (GitHub Pages, remote theme `bartlomiejmucha/blog@theme`).
Posts are in **English**, even when the user talks to you in Polish.
Audience: Sitecore / .NET developers. Content: practical field notes from real projects.

## 1. Gather input first

Before writing, make sure you know (ask only for what is missing):

- **Topic and the problem it solves** - what the reader arrived with.
- **Source material** - notes, commands, code, config, screenshots, links the user used.
  Never invent commands, versions, file paths, log output or behaviour. If a step is
  unclear, ask, or verify against official docs (e.g. doc.sitecore.com) and say so.
- **Exact versions** (e.g. *Sitecore XP 10.5.0 rev. 014188*) when the steps depend on them.
- **Related earlier posts** - check `_posts/` and link to them (series like the Docker
  articles 43 -> 44 refer back to the previous one).
- **Untested claims** - test anything you inferred rather than read, when an environment is
  available (ask before starting or changing one). Tell the user in chat what stays untested.

Read the 2-3 most recent posts in `_posts/` before drafting to re-calibrate the voice.

## 2. File and front matter

Path: `_posts/YYYY-MM-DD-<slug>.md`, slug = lowercase title, words joined with `-`,
punctuation dropped (`10.5` -> `10-5`). Use today's date unless told otherwise.

```yaml
---
layout: post
title: "How to deploy your files to Sitecore 10.5 Docker containers"
description: "One or two sentences with the main point of the post."
date: "2026-12-07 +0100"
tags: [Sitecore, Sitecore 10.5, Docker]
---
```

- `title`: usually "How to ..." for guides; plain statement otherwise. Title Case is NOT used -
  only first word and proper nouns capitalised.
- `description`: states the main point, not what the author did ("I collected..."). Rendered by
  the layout above the body - so the body must not repeat it.
- `date`: always `"YYYY-MM-DD +0100"` (existing convention, also in summer).
  A future-dated post shows locally only with `--future`, and on the live site only after a
  build on or after that date (GitHub Pages builds on push).
- `tags`: first `Sitecore` (if relevant), then the version tag (`Sitecore 10.5`,
  `Sitecore 10.4.1`), then topic tags. Reuse existing tag names exactly - list them with
  `ls tags/` and check spelling/casing inside the files (`tag: "..."`).
- No `image:` field for new posts (social cards are on hold - see `_tools/notes/seo-backlog.md`, F2).

### New tags need a tag page

For every tag that has no file in `tags/`, create `tags/<slugified-tag>.md`
(slug: lowercase, spaces and dots -> `-`, e.g. `Sitecore 10.5` -> `sitecore-10-5.md`):

```yaml
---
layout: tag
tag: "SXA"
title: "Tag: SXA"
description: "Articles tagged SXA."
permalink: /en/blog/tags/sxa/
---
```

## 3. Structure

### One topic only

- Write down the one question the article answers. Every section must help answer it.
- Don't define background terms the audience knows, and don't add related facts just because
  they came up in research.
- Offer anything interesting but off-topic to the user in chat, not in the draft.

### Layout

- **No `#` (h1) in the body** - the layout owns it. Never put an `h3` before the first `h2`.
- **Open with an `h2` that is the reader's question or the motivation**, e.g.
  `## Why Docker?`, `## Why not just copy the files in?`, `## Login is the easy part`,
  `## Sitecore on a Mac?`. Then 1-2 short paragraphs: the problem and why the obvious approach
  does not work.
- When the docs take a position on the topic, open with a short quote of it, then say where it
  doesn't hold.
- Headings read as questions/claims, not labels (`## Why it happens`, `## The fix`,
  `## Things to keep in mind`), not `## Background` / `## Summary`.
- **Step-by-step guides**: numbered `h2` headings - `## 0. Prerequisites`, `## 1. Extend \`.env\``,
  `## 2. ...`. Sub-steps as `### 5.1. ...`. Each step: what to do, the exact snippet, then one or
  two sentences explaining *why* or what a non-obvious line does.
- **Problem/solution posts**: `The problem` -> `Why it happens` -> `The fix` -> caveats/assumptions.
- Optional section with gotchas: `## Things to keep in mind` as a bullet list, each bullet
  starting with a **bold one-line claim** followed by the explanation.
- Add a short closing `h2` only if it gives a verdict, a next step or day-to-day usage, not a recap
  (`## Day to day`, `## No more rebuilds`, `## So does it work?`). End the post with:

  `Happy Sitecoring!`

  (Sitecore posts. For a short non-tutorial note, e.g. a PR announcement, it can be skipped.)
- Length follows the content: a short announcement can be ~150 words with 2-3 `h2`;
  a tutorial is as long as its steps need. Don't pad.

## 4. Voice and style

### Fewest words that still explain it

- Say each fact once. If a table, list or quote already says it, don't repeat it in prose.
- Explain why in one or two sentences, right where the question comes up.
- Cut sentences about the article itself: how it was researched, what it covers, what wasn't found.
- Don't repeat versions in the text if the tags cover them, unless a step depends on them.

### Voice

- First person singular for experience ("I ran this on...", "Some time ago I had to..."),
  "we" when walking through steps together ("we need three things"), "you" for the reader.
- Plain, direct, slightly conversational; short sentences. Mild personality is fine
  ("That is very handy.", "This one was an experiment.") - no hype, no marketing words,
  no emojis.
- Pay most attention to non-obvious constraints (e.g. Docker on Windows needs an
  empty target folder for a volume, so you can't mount onto `wwwroot`).
- Call out things the official docs don't mention ("What is not mentioned there is...").
- Mention failure modes and how to recognise them ("If you see *Skipping start of ...*
  instead, the volume is not mounted.").
- Be honest about scope, but in chat. The article mentions an untested claim only if it affects
  what the reader does.
- Use a plain hyphen with spaces ` - ` as a dash, not an em dash.

### Quoting the docs

- Back claims about what the docs say with a word-for-word quote (`>`) and a link to the exact
  section. Add a one or two sentence explanation only if the quote needs it.
- Check every quote against the page, and that every `#anchor` exists.

### Formatting conventions

- **Bold** for product/module names on first mention and key terms; *italics* for UI labels,
  menu items, paths shown as text, and quoted log messages (*Switch to Windows containers...*).
- `inline code` for files, folders, variables, commands, settings, class/method names.
- `<tags>` and `<placeholders>` always in backticks, otherwise they disappear from the page.
- Code fences with a space before the language: ```` ``` powershell ````, ```` ``` yaml ````,
  ```` ``` dockerfile ````, ```` ``` ini ```` (for `.env`), ```` ``` cs ````, ```` ``` xml ````,
  ```` ``` text ```` (folder trees, log output).
- Folder trees drawn with `├──`, `└──`, `│` in a `text` block.
- Show **complete** files/snippets when the reader must paste them; say where they go.
- Links: descriptive link text, official docs first. Internal links to other posts:
  `[previous article]({{ site.baseurl }}{% post_url 2026-12-02-how-to-run-sitecore-10-5-in-docker-with-spe-sxa-and-headless-services %})`
- YouTube: `{% include youtube-embed.html url="https://www.youtube-nocookie.com/embed/<id>" %}`
  and add a thumbnail to `assets/images/youtube/<id>.jpg`.

## 5. Images

- Folder: `assets/images/posts/NNN/` where `NNN` is the zero-padded **article number**
  = number of files in `_posts/` after adding the new post (`ls _posts | wc -l`).
- File names: lowercase, words joined with `-`, describing the content.
- Every image needs a kramdown attribute list with real pixel dimensions:

  `![Execute button in Sitecron admin panel](/assets/images/posts/042/execute-button-in-sitecron-admin-panel.png){: loading="lazy" width="1968" height="812"}`

- If the image is the **first content element** of the post, use `loading="eager"`.
- Keep screenshots reasonably sized (≈1400px wide max is plenty for the column).
- Validate with `bash _tools/scripts/check-images.sh`.

## 6. Review before handing over

- Go through the draft sentence by sentence and delete whatever the reader wouldn't miss:
  repeated facts, off-topic parts, sentences about the article itself.
- Re-read every command and code snippet against the source material; check that
  variable names in prose match the snippets (e.g. `.env` keys vs compose file).
- Check that all internal `post_url` slugs exist and all tags have pages.
- Run `bash _tools/scripts/check-images.sh` if the post has images.
- Optionally build locally (`bundle exec jekyll serve --future`) if the user wants to preview.
- Summarise for the user (in their language): file path, tags (marking new ones),
  open questions / things you could not verify.

## 7. Commit (only when the user asks)

Work on the `pages` branch. One commit for the new post with its tag pages and images:

```
Article NN: <Post title>
```

Follow-up changes to the same post: `Article NN: <what changed, lowercase>`
(e.g. `Article 43: clear solr-data before starting with SXA`).
