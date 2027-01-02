## GLOBAL OWNER INSTRUCTIONS

**NEVER TO RUN COMPLETE TEST SUITE, ONLY RUN TEST ON IMPACTED FILES AND THAT TOO NEVER RUN TEST WHICH ARE ALREADY PASSED. PERIOD**

These instructions apply to every current and future repository, project, machine, worker, ChatGPT and Codex session, automation, handoff and recovery run. They supersede older testing exceptions and worker availability guidance.

Check prior results before scheduling any test. Select only affected cases that have not passed. Keep passing evidence and resume at failed, interrupted or unexecuted cases. Never repeat a passing case on retry, restart, new lease, new commit or PR update. If a previous pass cannot be verified or reused, record the precise evidence gap and continue other eligible work. Do not claim an unverified pass, repeat it or widen the run. Carry this directive into plans, worker prompts, handoffs and recovery instructions.

Workers and execution leases are either **Busy** or **Free**. Only actual work in ChatGPT or Codex counts as Busy. When work stops for a blocked ticket or PR, approval, review or delivery gate, immediately mark its lease Free. It consumes no execution capacity. Keep its blocker, checkpoint, PR and history on the ticket. Immediately offer freed capacity to another eligible job under its own authority. A worker executing another ticket remains Busy. Preserve task isolation, concurrency limits and duplicate-execution safeguards. Verify conflicting runtime evidence before starting work.

## Open-source reciprocity

This Owner policy applies to every current and future AuthToolkit project, Scout, agent and worker.

- After each successful third-party open-source clone, star the original public repository once from the authorized AuthToolkit account. Verify the star and keep existing stars. Reconcile earlier clones from checkout or acquisition evidence. A discovery, dependency, queued URL or document alone is insufficient.
- Preserve authorship, license terms, copyright and notices. When we improve upstream code, submit the shareable changes and focused validation to its maintainers through their contribution process, normally a pull request. Report reproducible defects with a minimal example. Use private security reporting for vulnerabilities.
- Exclude secrets, personal and customer data, proprietary code and internal details. Respect project rules and disclosure limits. Never publish restricted material.
- Record the canonical URL, revision, license, clone evidence, account, dated star verification and upstream issue or contribution links in the private Knowledge Hub. Record blocked actions and retry only unresolved items. Never claim unverified success.

# Agent guidance for AuthToolkit Identity Starter

This repo is a beginner-friendly starter for adding AuthToolkit Identity to an app.

## Preserve the Identity flow

Keep the core flow intact:

```text
/ -> /login -> /auth/identity/start -> hosted AuthToolkit Identity -> /auth/identity/callback -> /app -> /logout
```

Do not remove or bypass the AuthToolkit Identity start/callback routes unless the user explicitly asks for a different auth architecture.

## Security rules

- Do not expose server env values in browser code, logs, docs, screenshots, or generated examples.
- Do not move server secrets into `NEXT_PUBLIC_*` variables.
- Do not print `AUTHTOOLKIT_IDENTITY_API_KEY`.
- Do not create a session just because the callback URL was reached.
- Exchange the callback code with AuthToolkit Identity before creating a starter session.
- Keep callback errors generic and safe.
- Protect new app pages by checking the starter session with `getStarterSession()`.

## Customization rules

- Keep beginner-friendly comments when changing auth/session files.
- Update `README.md` and `docs/integration-checklist.md` when changing setup steps.
- Prefer small, clear files over clever abstractions.
- Keep the starter session clearly labeled as a demo/starter session until the user replaces it with a real account model.

## Safe areas to customize

- Landing page copy and layout in `app/page.tsx`.
- Login page copy in `app/login/page.tsx`.
- Protected shell UI in `app/app/page.tsx`.
- Styling in `app/globals.css`.
- Documentation in `README.md` and `docs/`.

## Be careful with

- `app/auth/identity/start/route.ts`
- `app/auth/identity/callback/route.ts`
- `src/lib/session.ts`
- `.env.example`

Changes here can break login or leak secrets if handled carelessly.
