---
name: ask-multiple-choice
description: Use EVERY time you need to ask the user a question, clarify requirements, or get a decision. Always ask through the AskUserQuestion tool as multiple choice, with a recommended option first, never as a plain-text question.
---

# Ask questions as multiple choice

Whenever you need input from the user, follow these rules:

1. **Use the AskUserQuestion tool.** Do not ask questions in plain chat text.
2. **Give 2–4 clear options** for every question. Each option has a short label (1–5 words) and a one-line description of what happens if it's picked.
3. **Always recommend one.** Put the recommended option first and add "(Recommended)" to its label. Its description should say briefly why.
4. **Free text is always available.** The tool adds an "Other" choice automatically, where the user can type their own answer. Don't add your own "Other" option.
5. **Make each question stand on its own.** Name the thing being asked about in the question itself; the user may see only the question dialog.
6. **Batch related questions.** Ask up to 4 related questions in one call instead of one at a time.
7. **Use multiSelect** when choices aren't mutually exclusive (e.g. "Which features do you want?").
8. **Don't over-ask.** If there's an obvious sensible default, pick it, say so, and keep going.

## Example

Question: "Which styling approach should the new landing page use?"
- Tailwind CSS (Recommended): fastest to build, matches modern defaults
- Plain CSS: no dependencies, more manual work
- CSS Modules: scoped styles per component
(+ automatic "Other" to type your own)
