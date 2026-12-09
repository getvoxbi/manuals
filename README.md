# Voxbi manuals

This repository holds the source of the Voxbi manuals published at https://www.voxbi.com/manuals.

Each manual is a set of Markdown files, one JSON file and SVG figures. One glossary, shared by every manual and by the glossary page of the site, sits beside them. The `main` branch is what voxbi.com publishes. The site reads this repository and renders the files itself.

## Layout

```
README.md
LICENSE
glossary/<locale>/glossary.md
glossary/<locale>/ids.txt
<manual>/<locale>/manual.json
<manual>/<locale>/sections/<section>/section.md
<manual>/<locale>/sections/<section>/<chapter>.md
<manual>/<locale>/sections/<section>/images/<figure>.svg
```

- `<manual>` is the manual's `slug`, for example `voxbi-desktop`. It is also the URL part: `https://www.voxbi.com/manuals/<manual>/`. A manual may not be called `glossary`: that folder holds the shared glossary.
- `<locale>` is a language code, for example `en`.
- `<section>` and `<chapter>` are file names without `.md`. They are also the URL parts.
- Only these paths exist. Anything else in a manual folder is not part of the manual. A manual folder has no `glossary.md`: the site takes every manual's terms from the shared glossary, and does not read a `glossary.md` in a manual folder.

Today the repository holds one manual, `voxbi-desktop`, in `en`, and the glossary in `en`.

## manual.json

`manual.json` is the only file that knows order and grouping. The site builds the table of contents from it.

| Field | Meaning |
|---|---|
| `title` | Title of the manual. |
| `short_title` | Shorter name for breadcrumbs. Optional. Default: `title`. |
| `slug` | Folder and URL name. Same as `<manual>`. |
| `language` | Language of the pages. Optional. Default: `en`. |
| `audience` | One or two lines on who the manual is for. |
| `applies_to` | `app`, `platforms` (list) and `min_version`. Says which app and platforms the manual covers. `min_version` can be empty. |
| `support` | `label` and `url` of the support link. Optional. |
| `glossary_exclude` | Titles of glossary entries the site never marks in this manual, automatically or through an explicit link, such as the manual's own product names or a common word that collides with a term. Write the entry title; case does not matter. An "Also known as" name has no effect. Optional. |
| `visibility` | `hidden` or `public`. With `hidden` the site builds the manual's pages but keeps them out of search engines (`noindex`), the sitemap, `llms.txt`, the list of manuals and the site navigation; they open only by direct link. With `public` the manual is listed and indexed. A missing or unknown value counts as `hidden`. |
| `license` | License identifier. Always `CC-BY-ND-4.0`. |
| `groups` | List of `{ title, sections }`. Gives the order of the sections. `title` is a label for the group, empty for no label. `sections` lists section ids. |
| `sections` | Object keyed by section id (the folder name under `sections/`). |
| `sections.<id>.title` | Section title. It is the label of the menu entry in the app. |
| `sections.<id>.menu` | Where the reader finds the screen in the app. |
| `sections.<id>.roles` | Who uses the screen. Values: `user`, `queue agent`, `queue manager`, `validator`, `pbx admin`, `hr`, `host`, `visitor`. |
| `sections.<id>.chapters` | List of chapters in reading order. |
| `chapters[].id` | File name without `.md`. Also the URL part. |
| `chapters[].title` | Chapter title. If it differs from the front matter `title`, `manual.json` wins. |
| `chapters[].status` | `planned`, `written` or `published`. A `planned` chapter has no file. |
| `chapters[].summary` | One line shown under the chapter on its section page. |
| `chapters[].topics` | Titles of the topics, in order. They match the `##` headings of the file. |
| `chapters[].roles` | Roles for this chapter. Optional. Overrides the section's roles. |

A chapter listed in `manual.json` with the status `planned` has no file. The site leaves it out: it gets no page, it is not in the contents, the section page or the pager, and a link to it shows as plain text. In this repository every listed chapter has a file.

## Glossary

`glossary/<locale>/glossary.md` holds every entry of the Voxbi glossary. The site builds the glossary page (`https://www.voxbi.com/glossary`) from it, and marks the terms of every manual with it. It is produced by an export from Voxbi SA's private writing kit.

```markdown
# Voxbi glossary

## Call routing

### IVR (interactive voice response)

> Also known as: **auto-attendant**

An IVR is a keypad menu that plays an announcement and routes the caller by key to another IVR or a call flow.
Admins set each key's target in **IVR steps** and a **Default action** for callers who press no key.
With [Smart IVR](#smart-ivr) on, callers speak instead of pressing keys.

> Not to be confused with: [Call flow](#call-flow)
```

- `##` is a section. The glossary page ignores sections and sorts entries by title.
- `###` is one entry. Titles are in sentence case, except names such as `Voxbi Desktop`, and may hold an acronym with its expansion.
- The `> Also known as:` line is optional and comes first. Names are bold and comma separated.
- The `> Not to be confused with:` line is optional and comes last. It links other entries and can end with a sentence that says how they differ.
- A link to another entry is `[text](#id)`. No link leaves the glossary.
- The id of an entry is the slug of its title, by the rule for headings below: `IVR (interactive voice response)` is `ivr-interactive-voice-response`.
- The first sentence of an entry says what the term is, for example "A DID is a phone number that rings one extension directly". It is the card text in a manual and the description that search engines read from the glossary page. It has at most 200 characters. The site cuts a longer one at 200, so a longer one is an error to fix, with no exception.
- At most 500 entries, a title of at most 80 characters, the file at most 256 KB.

`glossary/<locale>/ids.txt` lists every id ever published, one per line. A renamed entry keeps its old id as a line `old -> new`, and the site gives entry `new` the anchor `old` too, so links to the old id still land on it. An id is never removed without such a line.

### Terms in a manual

The site links the first use of a glossary term in each topic of a page to its entry on the glossary page. Pointing at it, focusing it or tapping it opens a card with the short definition.

- The site matches every entry title and its short form: `IVR (interactive voice response)` matches `IVR` and `interactive voice response`. A parenthesis that is not the initials of the title is a qualifier and is not matched. A plural `s` or `es` is part of the match. Matching ignores case, except for an all-caps form or one with a capital inside a word (for example `eSIM`), which matches with the same case only.
- "Also known as" names are not matched automatically.
- An explicit link `[text](glossary:<id>)` marks a term where matching misses it, such as a synonym: `[keypad menus](glossary:ivr-interactive-voice-response)`. The id is an entry id or an old id of `ids.txt`. The export from the writing kit refuses an id that names no entry.
- `glossary_exclude` in `manual.json` turns marks off for the titles it lists, for automatic and explicit marks.
- No mark inside headings, bold labels, code, links, figure captions or table headers.
- At most 60 marks on a page.

## Chapter files

A chapter file starts with front matter between two `---` lines.

```markdown
---
title: Call forwards
manual: voxbi-desktop
section: settings
roles: [user]
applies_to: { app: Voxbi Desktop, platforms: [web, macos], min_version: "" }
index: [call forwarding, forward calls, divert]
legal: []
locale: en
---

## Create a forward
```

| Field | Meaning |
|---|---|
| `title` | Chapter title. |
| `manual` | Slug of the manual. |
| `section` | Id of the section the chapter belongs to. |
| `roles` | Who the chapter is for. Same values as in `manual.json`. Overrides the section's roles. |
| `applies_to` | `app`, `platforms` and `min_version`. Overrides the manual's `applies_to` for this chapter. |
| `index` | Words and phrases for the A to Z index. Each one links to the chapter. |
| `legal` | List of legal notices that apply to the chapter. Usually empty. |
| `locale` | Language code of the file. |
| `topic_titles` | Optional. `names` when the topic titles are names and not verbs. Used for overview chapters. |

Two more fields exist only in the private source: `reviewed` (the date a person checked the chapter) and `owner`. They are removed before a file reaches this repository. They never appear here, and the site must not expect them.

`section.md` has one field, `title` (the menu label). Its text is one line on what the screen is for.

## Markdown conventions

- The title comes from the front matter. A chapter has no `#` heading and no text between the front matter and its first `##`, except one optional `> [!NOTE]` block.
- Each topic is a `##` heading. Troubleshooting entries are `###` headings under a `## Troubleshooting` topic. There is no `####`.
- A topic renamed after other chapters link to it keeps its old anchor: `## New title {#old-anchor}`. The site uses `old-anchor` as the heading id and does not show the braces. Without braces the id is the GitHub-style slug of the title: lowercase, punctuation removed, spaces turned into hyphens.
- Links between chapters are relative file links with an anchor: `call-forwards.md#create-a-forward` in the same section, `../settings/call-forwards.md#create-a-forward` in another section. `../settings/section.md` points to a section page. The site turns each into the page URL. Links inside a page use `#anchor`.
- A paragraph that starts with `Related:` is the last line of a topic. It lists 1 to 4 links to other topics. The site shows it as a compact line.
- Figures are image links to SVG files in the section's `images/` folder, alone in their paragraph: `![What the figure shows](images/figure-name.svg)`. The alt text is under 155 characters. A title (`"Caption"`) is shown as a caption.
- SVG files hold text as text. Embedded fonts and images are `data:` URIs. A figure has no script, no event handlers, no `foreignObject` and no external links. The export refuses a figure that has any of these.
- Bold is only for labels as the app shows them, for example **Settings**. Code style is for what the reader types or reads as a value.
- A link to a glossary entry is `[text](glossary:<id>)` (see "Terms in a manual"). Without it, the site marks glossary terms by itself.
- Callouts are `> [!NOTE]` and `> [!WARNING]`. No other blockquotes.
- Menu paths are written **Settings** > **Phone**.
- A chapter has no link to an unpublished chapter. When a chapter that is not in this repository would have been linked, the text stays and the link is removed.

## Pages the site builds

The site builds these from the files above. There is no separate data file for them.

- Home page of the manual: title, `applies_to`, `audience` and the contents tree from `manual.json`.
- Section pages, from `section.md` and `manual.json`.
- Chapter pages, from the chapter files.
- Troubleshooting page: every `###` under a `## Troubleshooting` topic, grouped by section and chapter.
- Index (A to Z): from the `index` field of each chapter.
- No glossary page per manual. The glossary page is `https://www.voxbi.com/glossary`, from `glossary/en/glossary.md`.

## License

This work is licensed under CC BY-ND 4.0. You may copy and share it unchanged, in any format, but you may not publish a modified version.

When you share it, credit it this way: "Source: Voxbi SA, https://www.voxbi.com/manuals"

Voxbi and the Voxbi logo are trademarks of Voxbi SA. The license does not grant any right to use them.

Voxbi SA also allows the use of this content to train AI systems and to answer questions about Voxbi.

The full text is in [LICENSE](LICENSE).

## How changes get in

Open a pull request to `main`. Voxbi SA reviews it. When it is merged, voxbi.com publishes the change. Nothing else publishes content: a file that is not on `main` is not on the site.

The chapter files and the glossary are produced by exports from Voxbi SA's private writing kit, so a fix you propose here is also applied there.
