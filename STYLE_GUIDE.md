# Style Guide

*The Scribe's Guide to Seaworthy Markdown*

> **A dispatch from His Noodliness** *(original project satire, not scripture)*
>
> Let there be order among the noodles, but no tyranny among the scribes. Give each verse its number, each claim its source, and each reader room to think.

This guide applies to the `canon` repository. It is designed to be reusable across Bibliotheca Pastafariana without requiring a website framework, database or proprietary editor.

## 1. Voice and language

Use clear, accessible English for editorial content. Pirate imagery, playful headings and occasional expressions such as *Ahoy*, *matey*, *His Noodliness* and *RAmen* are encouraged in introductions, transitions and community-facing guidance. Keep substantive explanations, citations, metadata and rights statements precise. A reader should not need a pirate dictionary to find a reference.

Use the author's spelling, capitalization and dialect when transcribing a source. The English language policy applies to editorial prose, not to the fidelity of non-English sources. Put substantial translated editions in the `translations` repository and link to them. Never translate Piratese away in an original English text.

| Prefer | Avoid |
| --- | --- |
| The Loose Canon presents several creation narratives. | Everyone knows the FSM created the world this way. |
| This community describes its practice as... | All true Pastafarians must... |
| Aye, alternate readings are welcome. | Inaccessible phonetic dialect throughout an article. |
| Original project satire, not scripture | A fabricated statement attributed to the FSM as a historical quote. |

Use `Pastafarianism`, `Pastafarian`, `Flying Spaghetti Monster (FSM)`, `Loose Canon`, `Old Pastament`, `New Pastament` and `RAmen` consistently in editorial prose. Preserve variants in originals. Capitalize proper names and religious titles when appropriate, not every nautical noun.

## 2. Know what kind of text ye are writing

| `type` | Meaning |
| --- | --- |
| `scripture` | A source text presented by its authors or community as scripture. |
| `doctrine` | A documented teaching, attributed to a work or community. |
| `article` | A neutral editorial overview of a topic. |
| `commentary` | An attributed interpretation, comparison or argument. |
| `prayer` | A prayer or blessing, with provenance or explicit project authorship. |
| `ritual` | A description or primary text of a religious practice. |
| `creed` | A documented statement of belief. |
| `legend` | A religious narrative or legendary figure, identified as such. |
| `source-record` | Bibliographic or edition metadata without a reproduced full text. |

A `type` alone does not establish authority. Distinguish the editorial relationship to the text with `content_role`: `transcription`, `editorial`, `original-satire`, or `bibliographic`. A primary text stays a primary text even when it contradicts another one.

## 3. Files and folders

- Use UTF-8, LF line endings and a final newline.
- Use GitHub Flavored Markdown, `.md` extensions and lowercase `kebab-case` paths. Root administrative files may use conventional uppercase names (`README.md`, `LICENSE.md`, `SOURCES.md`, etc.).
- Prefer one coherent article, book or chapter per file. Split long works at their original structural boundaries, not at arbitrary word counts.
- Use a `README.md` as a directory index when helpful; do not create empty files solely to fill the planned tree.
- Use zero-padded numeric prefixes only when an original sequence matters, e.g. `01-book-of-midgets/`. Keep IDs independent of paths and display order.
- Put images in `media/img/` with descriptive filenames and documented rights. Avoid binary duplicates and unauthorized full-text PDFs.

## 4. The ship's manifest: YAML frontmatter

Content documents begin with YAML frontmatter. Administrative files and lightweight directory indexes are exempt. Use the same keys across repositories so that an eventual search index can read them.

Required keys:

| Key | Rule |
| --- | --- |
| `id` | Stable, globally unique dotted identifier beginning with the repository name. |
| `title` | Human-readable title. |
| `language` | BCP 47 language tag, normally `en`. |
| `type` | One of the values in section 2. |
| `content_role` | One of the four roles in section 2. |
| `status` | `draft`, `reviewed`, or `needs-review`; review is editorial, not theological. |
| `license` | Actual license; `LicenseRef-POSL-1.0` for original POSL-covered material. `NOASSERTION` when rights have not been established. |
| `sources` | List of source IDs and precise locators, or an empty list for wholly original material that makes no source-dependent claims. |

Useful optional keys: `authors`, `contributors`, `created`, `updated`, `tags`, `tradition`, `edition`, `transcription_notes`, `related`. Quote dates as `YYYY-MM-DD` strings and use lists consistently. `related` contains stable document IDs. An unknown license is not authorization to reproduce a text.

### Example: an editorial article

```yaml
---
id: canon.theology.revelation.open-canon
title: An Open Canon
language: en
type: article
content_role: editorial
status: draft
license: LicenseRef-POSL-1.0
sources:
  - id: LC-001
    locator: "Third Announcement Regarding Canonical Belief, vv. 8–18; printed p. 3"
tags:
  - revelation
  - scripture
---
```

### Example: a bibliographic record awaiting clearance

```yaml
---
id: canon.scriptures.loose-canon.first-edition
title: The Loose Canon (First Edition)
language: en
type: source-record
content_role: bibliographic
status: needs-review
license: LicenseRef-POSL-1.0
sources:
  - id: LC-001
    locator: "First edition, title page and table of contents"
---
```

Here the license covers the newly written bibliographic record only, not the underlying book. A transcribed third-party scripture instead carries its own verified license and edition details.

## 5. Editorial article template

```markdown
# Title

## Overview

A brief, attributed introduction to the subject.

## Scriptural Foundations

Relevant texts and specific citations.

## Interpretations

Different readings, communities and their context.

## Related Topics

Links to relevant documents, if available.

## References

Source IDs, locators and links to the register.
```

Use only relevant sections. For a prayer, recipe or ritual, the document may need a different structure. Use one H1, meaningful H2/H3 headings, standard Markdown tables and fenced code blocks with a language identifier. Avoid decorative markup that obscures meaning, long nested lists or heading levels chosen for appearance alone.

## 6. Transcribing the sacred texts

Follow the exact edition, book titles, sequence, chapter boundaries, verse numbering, wording, punctuation and meaningful emphasis. Do not add a chapter number when the original has none. Remove only mechanical PDF line wrapping, headers and footers; join hyphenated words only after checking the page. Record corrections to OCR or extraction errors in a transcription note. If the printed text itself contains an error, retain it and put any explanation outside the original text.

For verse-addressable text, use a stable HTML anchor followed by the source's verse number. For example, this is a fictional formatting sample, not a real verse:

```markdown
# Example Book

## Chapter 1

<a id="v-1-1"></a>
**1** [Original verse 1 goes here.]

<a id="v-1-2"></a>
**2** [Original verse 2 goes here.]
```

In works with no chapter divisions use anchors such as `v-1`, or `s-7` for numbered suggestions. Do not invent verse numbers; an editorial paragraph locator must be labeled as editorial. Cite the printed page separately from the PDF page whenever pagination differs. Verify anchors in GitHub before using them in other documents.

Preserve conflicting readings and edition differences in separate files or clearly labeled notes. Never merge competing passages into a supposedly definitive scripture.

## 7. Quotations, paraphrases and divine dispatches

These three forms must remain visually and semantically distinct.

**Quotation:** reproduce the exact words of an inspected source, within applicable rights and quotation limits, and give the author/work, edition and locator. Attribute a fictional deity's speech to the text that contains it, not to a verified historical speaker.

**Paraphrase:** write in your own words, without quotation marks, and cite the source. Example: The Third Announcement expects later councils to expand the Canon and allows contradictory texts to coexist (LC-001, vv. 8–12).

**Original satire:** label newly written in-character passages conspicuously. They are project-authored creative writing, not primary-source evidence.

```markdown
> **A dispatch from His Noodliness** *(original project satire, not scripture)*
>
> Aye, share thy sauce, but label thy jars.
```

Do not use a divine voice to disguise factual assertions, settle disputes or claim authority. Humor is a seasoning, not evidence. The [Loose Canon](SOURCES.md#lc-001), Third Announcement, vv. 13–18, itself invites readers to question sacred texts.

## 8. References and navigation

Maintain a source ID in [SOURCES.md](SOURCES.md) for each work or relevant distinct edition. In a content document, link to that entry using the appropriate relative path. Supply a specific locator in the prose or reference list. For an article under `theology/revelation/`, for instance:

```markdown
The collection explicitly allows conflicting accounts to coexist
([LC-001](../../SOURCES.md#lc-001), Third Announcement, vv. 11–12).
```

Prefer chapter and verse over unstable webpage anchors, add printed/PDF pages where relevant, and include section titles for web sources. For changing webpages record the date accessed. For reproducible research, record edition identifiers, commit hashes or lawful archived snapshots where available. Do not fabricate an archive URL or access date.

Use relative links inside a repository; use full GitHub URLs and stable document IDs across repositories. Avoid linking to a file that has not been created, unless the destination is explicitly described as planned. Use descriptive alt text for images and link text that makes sense outside its sentence.

## 9. Rights and review

The project license applies only to original or otherwise authorized contributions. Every reproduction or translation needs its own rights review; free access, a download button, a repository fork and silence from an author do not constitute permission. Record evidence in `SOURCES.md`. Preserve required attribution and license notices and mark adaptations when required.

Review metadata, factual claims, typography, links, citations and source fidelity before marking a file `reviewed`. Human verification is required for substantive AI-assisted material; record material assistance and its purpose where appropriate. No maintainer, tool or model is infallible.

The editorial aim is inspired by LC-001, Third Announcement, vv. 8–18, and Suggestions, nos. 11–12. For practical contribution rules, see [CONTRIBUTING.md](CONTRIBUTING.md).

**May every noodle find its place without being forced into the shape of another. RAmen.**
