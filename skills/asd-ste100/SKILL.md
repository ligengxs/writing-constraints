---
name: asd-ste100
description: >-
  Use ASD-STE100 as a writing reference only when the user requests
  creating, rewriting, or updating technical documentation as a deliverable,
  such as READMEs, technical specifications, operation manuals, maintenance
  procedures, release notes, and troubleshooting guides.
  Apply clarity principles to Chinese documentation without claiming
  formal compliance. Do not trigger for ordinary Q&A, technical explanations,
  code changes, code reviews, debugging, code comments, progress updates,
  or merely reading documentation. Allow explicit invocation for reviews
  and compliance checks.
---

# ASD-STE100 technical documentation reference

Use this skill to make technical documentation clear, direct, consistent, and unambiguous. Preserve the document's language, audience, technical meaning, required format, and requested scope.

## Scope and priority

- Use ASD-STE100 as a writing reference, not as a substitute for the official specification or its approved-word dictionary.
- Follow the user's requested language, format, audience, and level of editing. Use this skill to improve wording; do not silently expand the task.
- Treat existing project terminology, UI labels, commands, configuration, and authoritative technical sources as higher-priority facts than stylistic preferences.
- Apply the skill to prose, headings, tables, notes, warnings, and procedure text. Preserve code and other technical artifacts unless the user requests a technical correction.
- Do not apply English vocabulary restrictions or word-count rules to Chinese text. Do not translate unless the user asks for translation.
- If the available context does not establish a fact, ask one focused question or state the assumption. Do not invent behavior to make the prose sound complete.

## Compliance evidence gate

- Treat requests that claim formal `compliance`, `conformance`, or `certification` as a separate assessment, not as an ordinary style edit.
- For a formal assessment, obtain the applicable specification edition, writing rules, and approved-word dictionary. If they are unavailable, ask for them or explicitly downgrade the task to a reference-style clarity review.
- Report the sources and checks used, the checks not performed, and any unresolved interpretation. Do not infer official rule numbers, approved words, word limits, endorsement, certification, or full compliance from memory or from a URL alone.

## Workflow

1. **Identify the task mode.** Decide whether the user wants a draft, an edit, a focused review, or a formal compliance check. Note the target reader and document language.
2. **Read the source context.** Read enough surrounding text and available project references to understand terminology, procedure order, prerequisites, and expected results.
3. **Record invariants.** Before rewriting, preserve commands, code blocks, identifiers, paths, configuration keys, UI labels, links, numbers, units, conditions, exceptions, warnings, and requirement strength.
4. **Resolve uncertainty.** If the actor, condition, obligation level, expected result, or technical behavior is unclear, ask one focused question or flag the ambiguity. Do not guess.
5. **Revise or review.** Apply the rules below. Keep each change within the requested scope and retain the original technical meaning.
6. **Verify the result.** Check terminology, action order, requirement strength, artifact integrity, and unresolved factual ambiguity. Check commands, links, and examples against available sources when the task requires it.
7. **Deliver the requested form.** Return the edited text, update the requested file, or provide review findings. State assumptions and limits that affect correctness.

## Writing rules

### Terminology

- Use one consistent term for each component, state, operation, and role. Prefer the project glossary, the actual UI label, or the term used by the authoritative source.
- Do not replace a technical term with a simpler synonym when the meaning may change. If two terms have different meanings, keep the distinction explicit.
- Define an unfamiliar abbreviation at first use when the audience needs the definition. Keep the abbreviation consistent after that.
- Use the same term in headings, instructions, examples, expected results, and troubleshooting text.

### Sentences and paragraphs

- Prefer concrete words, explicit actors, and explicit objects. Use active voice when the actor matters; use passive voice only when the actor is unknown, irrelevant, or intentionally omitted.
- Keep each sentence to one main action or idea. Split long conditions, explanations, and action sequences without breaking their relationships.
- Put prerequisites and conditions before the action they control. Replace ambiguous pronouns with the specific component or role.
- Prefer direct verbs over nominalizations, idioms, vague qualifiers, and unnecessary synonyms. Keep necessary technical nouns and verbs.
- State facts and limits directly. Do not add filler, persuasive language, or unsupported certainty.

### Procedures

- Use a numbered list for an ordered procedure.
- Give each step one main action. Keep two actions together only when the second action is inseparable from the first and the combined step is clearer.
- Make the actor and object of each action clear. Use imperative verbs for operator instructions when the actor is the reader.
- Put prerequisites before the steps. Put the expected result immediately after the action or in a clearly labeled result section.
- Where the task needs an operational procedure, prefer this order: **Prerequisites → Warning → Numbered action → Expected result → Recovery or next step**. Omit sections that do not apply.
- Separate required actions, optional actions, explanations, notes, and warnings when combining them could cause an operator to miss a requirement.
- Keep commands and literal values in code formatting. Explain what the reader must replace and what the reader must leave unchanged.

### Requirements, conditions, and warnings

- Preserve the strength of requirements. Do not change `must`, `shall`, `should`, `may`, or an option into a different obligation level.
- Preserve negation, exceptions, sequence, conditions, units, limits, and numerical values. Do not infer a missing condition.
- Put an applicable warning before the hazardous action. Preserve its trigger, consequence, and required precaution. Do not invent hazards or unsupported safety claims.
- Keep a verification action as a verification action. Do not change “make sure X is disconnected” to “disconnect X” unless the source requires the operator to perform the disconnection.

### Technical artifacts and meaning

- Preserve commands, code blocks, identifiers, paths, configuration keys, UI labels, links, API names, filenames, and markup exactly unless the user also requests a technical correction.
- Do not change behavior, compatibility, defaults, error meaning, performance values, or support claims through a wording edit.
- If documentation conflicts with code, configuration, UI behavior, or an authoritative reference, flag the conflict. Do not silently choose one version.
- Keep examples minimal and faithful to the actual interface. Do not present an invented command, option, output, or result as real.

## Language and compliance handling

- **English:** Apply the clarity principles in this skill. Do not invent ASD-STE100 rule numbers, approved words, dictionary entries, or numerical limits.
- **Chinese:** Preserve Chinese unless translation is requested. Apply clear actors, explicit objects, consistent terminology, correct procedure order, and explicit conditions. Preserve the strength of terms such as `必须`, `不得`, `应`, and `可以`; do not normalize them into a different obligation level. Preserve actual UI labels, code, identifiers, and established bilingual terms. Review Chinese and English portions independently in bilingual documents. Chinese clarity editing is not, by itself, an official ASD-STE100 compliance determination.
- **Other languages:** Preserve the requested language and apply the general clarity principles. Do not claim that the result is formally ASD-STE100-compliant.
- **Formal compliance requests:** Use the applicable official specification edition and dictionary, or state that they are unavailable. Separate a reference-style edit from a compliance assessment. Identify the checks completed and the checks that could not be completed. Never describe a style pass as certified or fully compliant. Official source: https://www.asd-ste100.org/

## Task-specific delivery

- **Draft:** Produce the requested document in the requested format. Mark assumptions, placeholders, and facts that require confirmation instead of filling them with plausible details.
- **Edit:** Preserve the document structure and technical artifacts where possible. Return the edited text or update the requested file, then summarize material changes and unresolved questions.
- **Review:** Report consequential issues rather than rewriting unrelated sections. Use a table with the location, severity, issue and risk, concrete replacement, confidence or assumption, and unresolved factual question. Classify findings as `blocking ambiguity` (the reader cannot safely determine what to do), `technical risk` (the wording can cause incorrect behavior), `consistency` (terms or structure conflict), or `style` (clarity improvement without a material risk). Report `style` findings only when they affect clarity or the user requests them.
- **Formal compliance check:** State the specification edition, dictionary, and checks used. Report unsupported or unavailable checks explicitly; do not imply certification.

## Final quality gate

Before finishing, confirm that:

- each component, state, operation, and role has a stable term;
- each procedure step has a clear actor, action, and object;
- prerequisites and conditions appear before the actions they control;
- expected results and, where needed, recovery or next steps are stated;
- requirement strength, negation, exceptions, sequence, units, and numbers are unchanged;
- warnings appear before the actions they govern and retain their consequences;
- commands, code, identifiers, paths, labels, links, and markup remain valid;
- no unsupported behavior or safety claim was added or implied; and
- unresolved factual questions and compliance limits are stated.

## Non-normative examples

**English**

Original: “Prior to initiating the procedure, it should be ensured that the power supply has been disconnected.”

Reference-style rewrite: “Make sure that the power supply is disconnected before you start the procedure.”

The rewrite preserves a verification action. Change it to “Disconnect the power supply” only when the intended procedure requires the operator to perform that action.

**Chinese**

Less clear: “在执行删除操作之前，需要对服务停止状态进行确认。”

Clearer: “删除配置文件前，确认服务已停止。”

This example improves directness without changing the required verification. Keep source terms such as `必须` and `不得` unchanged unless the intended requirement has been confirmed.

## Official reference

For formal ASD-STE100 claims, use the applicable edition and dictionary from the official source: https://www.asd-ste100.org/.

This skill provides a writing reference. It does not provide certification or replace a formal standards review.
