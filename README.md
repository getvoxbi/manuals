# Voxbi manuals

This repository holds the source of the Voxbi manuals published at https://www.voxbi.com/manuals.

Each manual is a set of Markdown files, one JSON file and SVG figures. The `main` branch is what voxbi.com publishes. The site reads this repository and renders the files itself.

## Layout

```
README.md
LICENSE
<manual>/<locale>/manual.json
<manual>/<locale>/glossary.md
<manual>/<locale>/sections/<section>/section.md
<manual>/<locale>/sections/<section>/<chapter>.md
<manual>/<locale>/sections/<section>/images/<figure>.svg
```

- `<manual>` is the manual's `slug`, for example `voxbi-desktop`. It is also the URL part: `https://www.voxbi.com/manuals/<manual>/`.
- `<locale>` is a language code, for example `en`.
- `<section>` and `<chapter>` are file names without `.md`. They are also the URL parts.
- Only these paths exist. Anything else in a manual folder is not part of the manual.

Today the repository holds one manual, `voxbi-desktop`, in `en`.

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
| `glossary_exclude` | Glossary terms the site never links in this manual, because a common word collides with them. Optional. |
| `visibility` | `hidden` or `public`. With `hidden` the site builds the manual's pages but keeps them out of search engines (`noindex`), the sitemap, `llms.txt`, the list of manuals and the site navigation; they open only by direct link. With `public` the manual is listed and indexed. A missing or unknown value counts as `hidden`. |
| `license` | License identifier. Always `CC-BY-ND-4.0`. |
| `groups` | List of `{ title, sections }`. Gives the order of the sections. `title` is a label for the group, empty for no label. `sections` lists section ids. |
| `sections` | Object keyed by section id (the folder name under `sections/`). |
| `sections.<id>.title` | Section title. It is the label of the menu entry in the app. |
| `sections.<id>.menu` | Where the reader finds the screen in the app. |
| `sections.<id>.roles` | Who uses the screen. Values: `user`, `queue agent`, `queue manager`, `pbx admin`, `hr`, `host`, `visitor`. |
| `sections.<id>.chapters` | List of chapters in reading order. |
| `chapters[].id` | File name without `.md`. Also the URL part. |
| `chapters[].title` | Chapter title. If it differs from the front matter `title`, `manual.json` wins. |
| `chapters[].status` | `planned`, `written` or `published`. A `planned` chapter has no file. |
| `chapters[].summary` | One line shown under the chapter on its section page. |
| `chapters[].topics` | Titles of the topics, in order. They match the `##` headings of the file. |
| `chapters[].roles` | Roles for this chapter. Optional. Overrides the section's roles. |

A chapter listed in `manual.json` with the status `planned` has no file. The site leaves it out: it gets no page, it is not in the contents, the section page or the pager, and a link to it shows as plain text. In this repository every listed chapter has a file.

## glossary.md

`glossary.md` holds the glossary entries that this manual's text uses. The site links the first use of each term in a page to its entry and builds the glossary page from this file.

- One `## Terms` heading. Under it, each entry is a `### Term` heading followed by its definition in Markdown.
- A term title can carry aliases: `Do Not Disturb (DND)` matches both forms, and `Clock In / Clock Out` matches each half.
- Matching ignores case, accepts a plural `s` or `es`, and skips links, code, bold labels, headings and figures. A term with a capital letter inside a word (for example `eSIM`) or an all-caps acronym matches with the same case only.
- A definition can link to another entry with `[text](#term-id)`. The id is the lowercase title with punctuation removed and spaces turned into hyphens. The file holds only the terms the manual uses, and a link to a missing entry has already been turned into plain text.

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
- Glossary page: from `glossary.md`.

## License

This work is licensed under CC BY-ND 4.0. You may copy and share it unchanged, in any format, but you may not publish a modified version.

When you share it, credit it this way: "Source: Voxbi SA, https://www.voxbi.com/manuals"

Voxbi and the Voxbi logo are trademarks of Voxbi SA. The license does not grant any right to use them.

Voxbi SA also allows the use of this content to train AI systems and to answer questions about Voxbi.

The full text is in [LICENSE](LICENSE).

## How changes get in

Open a pull request to `main`. Voxbi SA reviews it. When it is merged, voxbi.com publishes the change. Nothing else publishes content: a file that is not on `main` is not on the site.

The chapter files are produced by an export from Voxbi SA's private writing kit, so a fix you propose here is also applied there.
