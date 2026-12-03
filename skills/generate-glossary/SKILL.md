---
name: generate-glossary
description: |
  Builds a DeepL glossary from the user's own material: a translation memory or bilingual export
  (.tmx, .tsv, .csv, .xlsx), documents with their translations, a list of term pairs, or a text whose
  product names must stay fixed. Use when the user asks to "make a glossary from this file", "turn our
  past translations into a glossary", "extract our terminology", "import these terms into DeepL" or
  attaches such a file or pastes a list of terms and wants DeepL to learn them. Not for adding or
  changing one or two terms in an existing glossary: edit the glossary directly.
license: MIT
metadata:
  author: DeepL
  version: "1.0"
---

# Generate a glossary from the user's material

## What this skill does

Turns material the user already has into a DeepL glossary, so that DeepL translates their terms the
same way every time. You pick the terms from the material yourself. Nothing is saved before the user
approves the terms.

## Rules for every step

- **You pick the terms.** Read the material and choose the terms yourself.
- **Terms come only from the user's material.** Each source term and each target term must appear in
  the user's file or message, in any inflected form, or be a product name that stays the same in both
  languages. Never add a term or a translation from general knowledge, and never offer other
  translations for the user's terms: an unusual translation is usually the user's deliberate choice.
- **Write terms in their dictionary form:** the nominative singular for nouns, the infinitive for
  verbs. DeepL adapts glossary terms to case, number and tense. Keep the user's spelling and capitals.
  Merge entries that have the same dictionary form, such as "file → Datei" and "files →
  Dateien".
- **Nothing is saved without a yes.** Show the exact terms first, then save them. The yes covers only
  what the table shows, so the table shows every change the save makes.
- **Do not name tools, steps or this skill to the user.** Say what you do in plain words.

## 1. Find out what the user has

Call `list-glossaries` first. It shows the glossaries that the terms could go into, and it tells you
early when the plan cannot save glossaries. Then read the material and choose the path from what it
contains.

| The user has | Path |
| --- | --- |
| Term pairs: a list, a table, a two-column file of short terms ("file → Datei") | **A. Import** |
| Translations: a translation memory or bilingual export (.tmx, .tsv, .csv, .xlsx), or a document and its translation | **B. Extract** |
| Only texts in one language | **C. Fixed names** |

Ask for the source and the target language only when the material does not show them. If you cannot
read the material, for example because it is not attached or its format cannot be opened, ask the user
to attach it or to paste an export as text. For a very large file, read it in parts, or work from a
large sample and tell the user which part you used.

## 2. Choose where the terms go

Do this before you show the terms.

- **Extend before you create.** If a glossary for the same subject exists, offer to add the terms to
  it instead of creating a new one. If DeepL says that the plan has reached its limit of glossaries,
  offer to add the terms to an existing glossary. Delete a glossary only when the user names it.
- **Read the glossary you extend.** Read its entries with `get-glossary-dictionary-entries` for each
  language pair you add to. Use the language codes exactly as the glossary shows them: `FR` and
  `FR-CA` are different dictionaries. A source term that the glossary already has gets the new target
  when you save.
- **For a new glossary,** use the root language codes, such as `DE`, unless the user asks for a variant.

## A. Import term pairs

1. Read every pair and write it in its dictionary form.
2. If one source term has two different targets, ask which one to keep.
3. Show the pairs as a table (see "Show the terms").

## B. Extract terms from translations

1. Pick the terms that must always be translated the same way: product and brand names, names of
   features, plans and screens, and recurring terms of the user's field. Prefer terms that the user
   translates in their own way, where a general translation would differ.
2. Take each target term from the user's translation, not from your own knowledge, and write both
   terms in their dictionary form.
3. If a source term has several meanings in the material, such as German "Bank" (bank or bench), do
   not add it on its own: a glossary entry applies in every context. Add the short phrases from the
   material that show each meaning, with their translations from the user's translation.
4. If the user translates one term in two ways, show both and ask which one to keep.
5. Show the terms as a table (see "Show the terms").

## C. Fixed names from texts in one language

The material has no translations, so there is nothing to take target terms from. Offer only the names
that must stay the same in every language: product, brand and feature names. Show them as pairs with
the same source and target, and ask the user to confirm. For other terms, ask the user for their
translations. Never translate a term yourself.

## Show the terms

Show one table with the source term and the target term.

- Where you changed a term to its dictionary form, show the form from the material too
  (Dateien → Datei).
- When you extend a glossary, mark each term as new, changed (old target → new target) or already
  there.

End the message with a question that asks the user to confirm or to remove terms. When terms would
change, ask which target to keep for each one.

## Save the terms

1. For a new glossary, call `create-glossary`.
2. Add the confirmed terms with `update-glossary-entries`, once for each language pair.

## When the glossary is saved

Tell the user its name and how many terms it has, and that you apply it from now on when they
translate from the source into the target language. When you translate with it, pass its id as
`glossaryId` together with `sourceLang`.
