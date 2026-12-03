---
name: generate-style-rules
description: |
  Builds a DeepL style rule set from the user's own material: a company or brand style guide, sample
  texts written in the wanted style, or writing rules the user lists. Use when the user asks to "set up
  our style guide in DeepL", "make translations follow our tone", "learn our writing style from these
  texts", "create style rules from this document" or attaches a style guide or sample texts for DeepL to
  follow. Not for a single tone or formality wish for one translation: pass it with that translation.
license: MIT
metadata:
  author: DeepL
  version: "1.1"
---

# Generate style rules from the user's material

## What this skill does

Turns the user's style guide, sample texts or listed rules into a DeepL style rule set, so that every
translation into that language follows the user's style. You write the rules from the material
yourself. Nothing is saved before the user approves the rules.

## Rules for every step

- **You write the rules.** Read the material and write the rules yourself.
- **Rules come only from the user's material.** Never add a rule from general knowledge.
- **Only rules that a translation can apply.** Keep rules about how texts are written: tone, form of
  address, spelling, numbers, dates, punctuation, capitals, terms to use or avoid. Leave out advice on
  what to write about, layout, images and the structure of a document. Fewer, clear rules translate
  better than many vague ones.
- **Ask about conflicting rules.** All rules of a set apply to every translation together, with no
  order among them. When the material contradicts itself, for example formal address in one section
  and informal address in another, ask which rule to keep.
- **Nothing is saved without a yes.** Show the exact rules first, then save them. The yes covers only
  what the list shows, so the list shows every change the save makes.
- **Do not name tools, steps or this skill to the user.** Say what you do in plain words.

## 1. Read the material and choose the language

If you cannot read the material, for example because it is not attached or its format cannot be
opened, ask the user to attach it or to paste the text.

A rule set has one language: the target language of the translations it applies to. This is often
not the language of the material, for example an English brand guide used for German translations.
When the material does not show which languages the user translates into, or has sections per
language, ask which target languages the rules are for. Make one set per target language, with only
the rules that apply to it. Use the root code, such as `de`, unless the user asks for a variant such
as `de-CH`.

| The user has | What to take from it |
| --- | --- |
| A style guide or listed rules | Each rule it states, with its meaning kept. Write it as one positive directive that says what to do and when, and split a rule that combines several. |
| Sample texts in the wanted style | Only patterns that the samples show clearly and repeatedly, such as the form of address, the date format or British spelling. A pattern that appears only once or twice is not a rule: leave it out of the set and, if it seems useful, mention it after the rules as a possible addition for the user to confirm. |

## 2. Choose where the rules go

Do this before you show the rules.

- **Extend before you create.** Call `list-style-rule-sets`. If a set for the same language and
  subject exists, offer to add the rules to it. If DeepL says that the plan has reached its limit of
  style rule sets, offer to add the rules to an existing set for the same language. Delete a set only
  when the user names it.
- **Read the set you extend** with `get-style-rule-set`. Compare its predefined rules and its custom
  instructions with the new rules. Leave out a new rule that the set already has. Where a new rule
  changes an existing one, show it as a change.

## 3. Write and confirm the rules

1. Check `list-predefined-style-rules` for the language. Where a predefined rule says the same as a
   rule of the material, use the predefined rule with the matching option.
2. Write every other rule as one custom instruction: a short label and the rule in at most 300
   characters, in English or in the target language. A set holds at most 200 custom instructions.
   Set `sourceLanguage` only for a rule that applies to one source language.
3. Show the rules as a short list, grouped by topic: the predefined rules, then the custom
   instructions. When you extend a set, mark each rule as new or changed (old → new). End the message
   with a question that asks the user to confirm or to remove rules.

## 4. Save the rules

Make these calls one at a time, and wait for the result of each call before you make the next one.
DeepL can reject changes to the same set that arrive at the same time.

1. For a new set, call `create-style-rule-set`.
2. Enable the predefined rules with `update-style-rule-set`. Its rules replace all enabled rules, so
   when you extend a set, pass the rules that it already has together with the confirmed ones.
3. Add each new custom instruction with `create-custom-instruction`. Change a confirmed changed
   instruction with `update-custom-instruction`, and pass its current `sourceLanguage` from
   `get-style-rule-set` unless the confirmation showed a change of scope.
4. Call `get-style-rule-set` and check that every confirmed rule is in the set.

## When the rules are ready

Tell the user the name of the set and its language, and that you apply it from now on when they
translate into that language. When you translate with it, pass its id as `styleId`.
