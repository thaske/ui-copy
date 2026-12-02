---
name: ui-copy
description: Write and review user-facing product text. Use when building or changing screens, buttons, forms, helper text, empty states, errors, confirmations, or CLI output, even when the task does not explicitly request copy.
---

# UI copy

Start with no extra copy. Write for someone who never saw the ticket, prompt, mockup notes, or previous version.

## Decide what belongs before editing words

For this state, what is the person trying to identify, decide, or do next? Use that answer to choose what to show. Existing UI is not a requirement; neither is every field the source provides.

- **Review the space, not just the string.** Imagine removing the entire block. If the surrounding app already names the product, a shorter brand banner still wastes a row. Remove the container and its spacing, not just its text. Keep groupings, accessible names, readable type, and usable targets where they help.
- **Identify the item, don’t transcribe the record.** Use the smallest combination a person recognizes in this list (for example, a course code and title). Add a distinguishing detail when two choices would otherwise look identical. Keep the full record and its stable key for the operation; they need not be the visible label.
- **Report the outcome of the action actually taken.** A successful check is not a successful submission. Prefer a clear source message to a redundant or contradictory app-generated prefix. If a parser cannot classify a message, that is not evidence that the user’s outcome is unknown. If the outcome really is uncertain, say what to check before retrying.
- **Match the scope of the message to the event.** One account-level denial needs one reason and a useful next step, not a failure line for every item on screen. A partial success *does* need item-level distinctions. When unrelated records appear as outcomes, fix what the UI treats as a result rather than merely hiding or renaming the prefix.

## Prevent instruction-to-UI leakage (prompt bleed)

**Is this about using the product, or about building it?** Before writing, separate behavior requirements, implementation constraints and developer notes, and wording explicitly intended for users. Treat only the last category as copy to carry over. Write additional text only when the user needs it.

- Implement the behavior; do not narrate the instruction. “Validate the CSV” means validate it and explain failures users can fix, not add a paragraph about validation. Paraphrasing an internal note does not make it user-facing.
- Apply conditional instructions only in the state where they matter. “Make it clear if this needs elevated privileges” calls for guidance when privileges are needed, not “No sudo required” on a routine success path.
- Use the product’s existing vocabulary. “System prompt” belongs in a prompt editor; “Built with semantic HTML as requested” is about how the product was built. Judge the meaning in context, not by a keyword blacklist.
- Avoid change narration such as “now,” “no longer,” “improved,” or “v2” in permanent UI. Use those words when they describe something the user actually needs to know, not to memorialize the task. “New report” is fine when it creates a report.

## Cut filler

**What would the user miss if this were gone?** Keep text that helps someone identify something, understand a meaningful state, make a decision, take an action, or recover from a problem. Filler can be entirely unrelated to the prompt.

- Fix an unclear label or control before adding prose to explain it. Prefer useful data and clear controls over text explaining the screen. Cut subtitles that restate headings, instructions that narrate obvious controls, generic reassurance, privacy slogans, and boilerplate disclaimers. Keep required notices and information that changes a decision.
- Use short, specific labels. Keep visible and accessible labels, field requirements, and consequences that users need to act safely. Do not rely on placeholder text as a label.
- Make errors actionable: say what happened in terms the user understands and give a real next step when one exists. Do not invent a cause or suggest an action that cannot help.
- Put help where it is needed. Keep rare setup or import instructions with that workflow instead of on everyday screens. Disclose detail on demand, but show prerequisites and important consequences before the user commits.

| Instead of                                              | Use                                                            |
| ------------------------------------------------------- | -------------------------------------------------------------- |
| **Reports** / “View and manage your reports here.”      | **Reports**; drop the subtitle.                                |
| “Click the button below to download.”                   | **Download CSV**                                               |
| “We no longer support inline CSV imports on this page.” | Omit on the reports page; put instructions in the import flow. |
| “Invalid input” for a missing CSV column                | “Add a ‘Building ID’ column and upload the CSV again.”         |

## Review what ships

Review two things separately:

1. **What the person sees.** Inspect the rendered surface at its actual width, including surrounding app chrome. Use realistic labels and several rows, not just an empty shell. Notice what wraps, repeats, or pushes the primary action out of view. Remove unnecessary blocks before shrinking text or controls.
2. **What the output claims.** Trace a representative source response through to its displayed text. Compare the normal case with the easiest state to confuse with it: validation vs. submission, one blocked operation vs. mixed item results, or a lost reply vs. a confirmed failure. Include empty and error states where relevant. A passing parser test doesn't verify the final wording; a screenshot with idealized data doesn't verify its meaning.

If rendering or representative data is unavailable, say which part you could not verify.

References: [Codex #17224](https://github.com/openai/codex/issues/17224), [Anti Prompt Bleed](https://github.com/eimexdev/Anti-Prompt-Bleed/blob/main/anti-prompt-bleed/SKILL.md), [Unslop UI](https://github.com/felipebasurto/unslop-ui/blob/main/skills/unslop-ui/SKILL.md), and [GOV.UK’s interface-writing guide](https://www.gov.uk/service-manual/design/writing-for-user-interfaces).
