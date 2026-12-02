---
name: ui-copy
description: Write and review user-facing product text. Use when building or changing screens, buttons, forms, helper text, empty states, errors, confirmations, or CLI output, even when the task does not explicitly request copy.
---

# UI copy

Start with no extra copy. Write for someone who never saw the ticket, prompt, mockup notes, or previous version.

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

Check the rendered screen or command output in normal, empty, and error states as applicable. Check headings, intros, and helper text, plus sample data, accessible names, and user-facing metadata where present. Apply both questions: remove leaked instructions or translate them into information users actually need; then cut filler without stripping meaningful labels, status, or recovery instructions.

References: [Codex #17224](https://github.com/openai/codex/issues/17224), [Anti Prompt Bleed](https://github.com/eimexdev/Anti-Prompt-Bleed/blob/main/anti-prompt-bleed/SKILL.md), [Unslop UI](https://github.com/felipebasurto/unslop-ui/blob/main/skills/unslop-ui/SKILL.md), and [GOV.UK’s interface-writing guide](https://www.gov.uk/service-manual/design/writing-for-user-interfaces).
