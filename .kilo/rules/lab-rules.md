# Skill Lab — Sandbox Rules

1. Only create a new route folder inside `src/app/<test-name>/page.tsx` when asked to run a specific test.
2. NEVER overwrite or modify an existing test folder in `src/app/` unless explicitly named in the prompt.
3. Keep `src/app/globals.css` strictly neutral. Load test-specific fonts (`next/font/google`) and colors on each test page's root wrapper (or a local `styles.module.css` inside that test folder).
4. Leave a short `NOTES.md` inside each test folder recording the skill(s) tested, prompt summary, and what worked or failed.
5. Run `npx tsc --noEmit` after every test build to verify zero TypeScript errors.