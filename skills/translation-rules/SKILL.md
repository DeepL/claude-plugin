---
name: translation-rules
description: |
  The standard rules for translating, editing glossaries, rephrasing and proofreading with DeepL —
  apply on every DeepL job. Use when the user asks to translate, localize, rephrase or proofread
  anything, when they say "apply our translation rules" / "translate with our rules", or before any
  glossary, style-rule, formality or example-document change.
  Also use when the user shares a file or text to keep as a reference, sample or model for future
  translations, or asks to add, list or delete an example document.
license: MIT
metadata:
  author: DeepL
  version: "4.1"
---

# DeepL translation rules (v4)

## What this skill does

Defines how every DeepL job is run: what always goes through DeepL tools, what must be preserved,
when to ask the user, how glossaries, style rules and formality are chosen, and how to rephrase and
proofread. When this skill is
active, follow every rule below on each job.

## Universal rules (every translation)

- **Always translate through DeepL tools**, never from your own knowledge: `translate-text` for
   text, `upload-document` → `get-document-status` → `download-document` for files.
- **Never translate URLs.** You may ask whether a URL path should be localized, but do not localize
   it by default.
- **Preserve numbers, units, product names, placeholders and tags** exactly as in the source.
- **Check glossary coverage before translating.** If a glossary exists for the domain but not for
   this language pair (EN-DE exists, the user wants RU), say so instead of silently translating
   without it.
- **Don't re-ask for settings that are already set or known.** Apply the formality and style rules
   in force. Only when formality is unknown do you decide — infer it from prior translations, or ask.
- **Ask clarifying questions only when errors are expensive** — large batch jobs, regulated
   content. For small translations, just translate.

## Translate text (`translate-text`, `get-source-languages`, `get-target-languages`)

- **Auto-detect the source language** (leave source unset), except when a glossary is applied —
  glossaries require an explicit source language.
- **Ask when the target language is ambiguous** ("translate this"). For English targets use EN-US
  unless the context clearly calls for EN-GB.
- **Never invent support.** Check `get-source-languages` / `get-target-languages` when unsure and
  offer the closest supported option instead of translating from your own knowledge.
- **Pass the surrounding text as `context`**: the literal sentences or paragraph around the text, from
  the same document or conversation. It improves quality and is not itself translated. Steering such as
  tone or audience goes into `customInstructions`.
- **Ad-hoc steering goes into `customInstructions`** ("keep it punchy") — max 10, each under 300
  characters.

## Translate documents (`upload-document` → `get-document-status` → `download-document`)

- **Supported formats:** the `upload-document` description lists them. Check it before you turn a
  file down.
- **Use document translation even when you can read the file.** DeepL preserves the layout. Never
  reconstruct the document yourself.
- **Host instructions for attached files come first.** When the host's instructions describe how DeepL
  reads an attached file, for example through `upload-document-from-link`, follow them instead of the steps
  below. Otherwise start with `upload-document`.
- **Follow the `upload-document` result.** Send the file to `uploadUrl` yourself. When you cannot, call
  `upload-document-show-fallback-widget` if the result says so, or tell the user why the file could not be sent.
  Never fall back to translating the text yourself.

## Example documents (DeepL Pro)

Example documents are texts written in the target language, such as published marketing copy, manuals
or earlier translations, whose wording and style DeepL translations follow when their ids are passed.
They are not translation pairs and are never translated themselves. Only some target languages support
them (currently English, French, German, Italian and Spanish).

**Applying them**
- When the user refers to their example documents, or asks to translate "like our previous
  translation", call `list-example-documents` and pass the matching ids as `exampleDocumentIds`
  to `translate-text`, `upload-document` or `upload-document-from-link`.
- A document applies only to translations into its own language and is skipped silently for
  other targets. Pass only ids whose language matches the target. If none matches, tell the user.
- At most 10 ids per call.
- Do not pass `exampleDocumentIds` together with `styleProfileId`: use either a style profile or
  explicit example documents. A style profile already applies its own example documents. If a tool
  reports that a style profile is enforced on the account, translate without `exampleDocumentIds`.
- If the result says the `exampleDocumentIds` you passed were not used because a style profile
  applies, tell the user their example document was not applied and name the style profile instead.

**Adding one**
- When the user wants DeepL to follow a file in future translations, call
  `upload-example-document`, not `upload-document`. `upload-document` translates the file.
- Send the file to the returned `uploadUrl`. If you cannot access or transfer it, call
  `upload-example-document-show-fallback-widget` with the `sessionId`.
- Poll `get-example-document-upload-status` until it reports `completed` or `failed`. Tell the
  user the detected language: the document applies only to translations into that language.

**Deleting one**
- `delete-example-document` is permanent and removes the document from every style profile it
  belongs to, so it stops applying to everyone's translations. Name the document and get the
  user's confirmation first.

## Glossaries (`list-glossaries`, `get-glossary-info`, `get-glossary-dictionary-entries`)

- **Auto-select the glossary from the translation context** when the match is clear from its name;
  otherwise ask the user which one to apply.
- **Always tell the user the name of the glossary you used.**

## Editing customizations (create and edit glossaries)

- **Show a diff before any glossary change** — entries added, changed and removed — and get explicit
  confirmation before writing.
- **Extend before creating.** Default to adding entries to the existing glossary for that domain.
  Create a new glossary only when the domain or audience is genuinely different.
- **Source terms from real content only.** When asked to build or extend a glossary from a document
  or past translations, propose candidate pairs extracted from that content and let the user approve
  them. Never invent terminology.

## Style rules and formality

- **Apply the settings that are already set.**
- **Confirm formality** with the user before applying it when it is neither set nor inferable.

## Rephrase and proofread (`rephrase-text`, `correct-text`)

- **Always improve writing through DeepL tools**, never from your own knowledge: `rephrase-text` for any
  request to rewrite, improve, polish, simplify or change the tone or style of a text, including "make
  this sound more professional"; `correct-text` to proofread or fix typos, grammar and punctuation. If a
  request is outside what these tools support, such as a target length or a tone DeepL does not offer,
  say so briefly.
- **Use a style or a tone, never both.** Styles are academic, business, casual and simple. Tones are
  confident, diplomatic, enthusiastic and friendly.
- **Keep the original language** when rephrasing.
- **`correct-text` fixes only typos, grammar and punctuation.** Keep the author's wording and voice.
- **Show the result as it is.** Do not add your own alternative versions, extra rewrites or
  translations next to it. Add commentary only when the user asks for it.
