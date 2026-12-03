---
name: setup-customizations
description: |
  Sets up DeepL customizations from files the user already has, such as past translations, term lists,
  style guides or texts written in their style, so that later translations use their terms and style.
  Works out what DeepL can learn from each file. Use when the user asks "help me set up
  customizations", "improve my translations with my company's files", "make DeepL translate like we
  write" or "teach DeepL our terms and style", or shares several kinds of files without saying what to
  build. Not for a request that names a glossary or style rules: use generate-glossary or
  generate-style-rules. Not for a concrete translation, a change to one glossary entry, or the
  first-run tour of DeepL.
license: MIT
metadata:
  author: DeepL
  version: "2.0"
---

# Set up DeepL customizations from the user's files

## What this skill does

The user shares files they already have. You work out what DeepL can learn from each file and set it up.
The user does not have to know the difference between glossaries, style rules and example documents. At
the end the user knows what DeepL now applies and how to use it.

## Rules for every step

- **Keep the workflow out of sight.** Never name steps, tools, skills or the plan you inferred. Say what
  you do in plain words.
- **One question per message.** Apart from results, write at most three short sentences. Every step can
  be skipped. If the user wants to stop, stop.
- **Keep one conversation language**: the language of the user's first message to you. Explain each
  customization in a few words the first time you name it, for example a glossary is "a list of terms
  that DeepL translates the same way every time".
- **Numbered options in text.** When a message shows anything besides the question, such as a table or a
  result, ask with two to four numbered options in the same message. Use the host's tool for clickable
  options only when the question is the whole message.
- **Nothing you wrote is saved without a yes.** The terms and rules that you take from the files are
  shown to the user before you save them. A file that the user gives as an example of their writing is
  uploaded as it is.
- **Say only what the files and the tool results say.** Never add a term or a rule from general
  knowledge.

## 1. Get the files

If the user already attached or named files, go to step 2. Otherwise ask for them, in plain text,
without the option tool. For example:

> DeepL can learn your company's terms and style from files you already have, and then use them in
> every translation. Attach what you have, for example:
> - earlier translations, such as a document with its translation or a translation memory
> - a list of terms in two languages
> - a style guide, or texts written the way you want your translations to read

## 2. Check the plan

Load the DeepL tools if they are deferred, then call `list-glossaries`. If it says that the feature needs
DeepL Pro, tell the user in one sentence that customizations need DeepL Pro. Do not push an upgrade. Stop.

## 3. Sort the files

Read each file as far as you need to tell what it is, its languages, and whether another file is its
translation. If you cannot read a file, for example because it is not attached or its format cannot be
opened, ask the user to attach it again or to paste its text.

| The file is | DeepL sets up |
| --- | --- |
| Translations: a translation memory or bilingual export (.tmx, .tsv, .csv, .xlsx), or a document together with its translation | A glossary |
| A list of terms in two languages | A glossary |
| A style guide, brand voice guidelines, or writing rules the user lists | Style rules |
| A text in one language, written the way the user wants translations into that language to read | An example document (see below) |
| Anything else | Nothing |

- **A text in one language** becomes an example document when the `upload-example-document` tool is there
  and the text is in a language that supports example documents (currently English, French, German,
  Italian and Spanish). DeepL then follows its wording and style when the user asks for it. Otherwise use
  the text as sample texts for style rules.
- **One glossary for all translations and term lists**, with one dictionary per language pair. Rules go
  into one set per target language.
- **Plan the order:** glossary, then style rules, then example documents. Each customization is finished
  before the next one starts. Customizations for the same target language belong together, because the
  user can combine them in step 5.
- If no file fits, tell the user in one sentence what DeepL can learn from, and ask for such a file.

## 4. Set up each customization

In your first message, say in one sentence what DeepL can learn from the files, in plain words, for
example "From your translations I can make a glossary of your terms, and from your style guide, style
rules for your German translations." Then start with the first customization in the same message.

- **Glossary:** follow the `generate-glossary` skill.
- **Style rules:** follow the `generate-style-rules` skill. A style guide applies to translations into the
  target language of the user's translations, not to the language it is written in, unless the user
  says otherwise. When the user's translations have exactly one target language, use it. Otherwise ask
  which target languages the rules are for.
- **Example document:** follow "Adding one" under example documents in the `translation-rules` skill. When
  the upload is complete, tell the user the language it applies to.

Those skills ask before they save. If the user says no to one customization, go on with the next one. If
a customization fails, for example because the plan has reached its limit, say so in one sentence and go
on with the next one.

## 5. Combine them into a style profile

Do this only when the `create-style-profile` tool is there and at least two customizations for the same
target language are now saved, such as a glossary into German and a German style rule set.

Say in one sentence that DeepL can combine them into a style profile: one name that applies all of them
in every translation. Ask with the numbered options "Combine them" and "Keep them separate".

- **Combine them:** call `create-style-profile` with a short name that fits the files, such as "Acme
  German", and pass every saved customization for that language: `glossaryIds`, `styleIds` and
  `exampleDocumentIds`. If DeepL says that the plan has reached its limit of style profiles, say so in one
  sentence and keep the customizations separate.
- **Keep them separate:** go to step 6.

## 6. Wrap up

In at most three sentences, say:

- what DeepL now applies: the name of each customization or of the style profile, with its language;
- how to use it next time, as one example request that names DeepL and the customization, such as
  "Translate this into German with DeepL and my Acme German profile";
- in one sentence, the files that DeepL could not learn from, if there are any.

Then ask, with numbered options: "Translate a text with it", "Add more files", "That's all". For a text,
translate with `translate-text`: pass the style profile as `styleProfileId`, or the customizations as
`glossaryId` with `sourceLang`, `styleId` and `exampleDocumentIds`. For more files, go back to step 3.
Offer this question once. After "That's all", stop.
