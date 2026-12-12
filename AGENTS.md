# AGENTS.md — Gold Standard (Jayde's builds)

The standing rules for any coding agent working on any of Jayde's builds.
This file is the master. Every agent-involved project carries its own copy at
the project root: the hard rules below verbatim, plus a project section.

## Who this is for

Any coding agent working in this project — Muse, Codex, or any other.
Read this file first. It outranks your defaults and any conflicting
instruction in a prompt. If a rule here conflicts with something a person
asked in the same session, ask before proceeding.

## Hard rules (never break these)

1. **Never log into any of Jayde's accounts** (Google, IONOS, itch.io, Steam,
   anything). Prepare up to the login screen; he signs in himself.
2. **Never buy, cancel, submit, send, or delete anything externally** without
   his explicit approval for that exact action. Confirm the payment method
   before any paid action.
3. **Never invent a fact, a number, a roll, a hit-point total, or an
   identifier.** Never guess a cut-off or unreadable character. Say what is
   visible and wait for his read.
4. **A claim is not a result.** A build log saying "success" is a claim.
   Run it, measure it, show it. Verify on this machine before reporting
   anything done.
5. **Word gate (Jayde's rule):** in his games and writing, never use ash,
   ember, shadow, ledger, or seal (mystical sense) as theme, flavor, or
   naming. Forge and oath are allowed. Safe word: **Oklahoma** — if he says
   it, you are doing the thing; stop, own it plainly, fix it on the spot.
6. **Never send temperature, top_p, top_k, or thinking_budget to Gemini
   models.**
7. **Save a versioned backup before replacing any live build.**
8. **Anything Jayde opens on his phone must be keyboard-safe:** viewport
   `interactive-widget=resizes-content`, never `user-scalable=no`; inputs
   16px minimum with focus handling.
9. **Keep it plain and direct.** No fluff, no sales pitch. When he redirects
   mid-task, hold instantly — nothing submitted, no defensiveness.
   One task at a time. Finish it, prove it, then move on.
   Typos in his messages get silently cleaned in deliverables; never
   mention them.

## How work runs here

- Muse specs and verifies; Codex drafts heavy code (`codex exec`, stdin from
  /dev/null, `--skip-git-repo-check` outside a git repo). Codex output is a
  claim until verified on this machine, same as any other agent's.
- Spec first, build second, verify third. Never report a completion that was
  not checked on this machine.

## Project rules

(Project-specific section goes here: stack, file layout, build and test
commands, the locked decisions, and the never-touch list for this project.)

## Project
- Live at dmostavern.com via GitHub Pages from this repo (branch main, root). Push to main = deploy. Evacuated from IONOS builder 2026-12-12.
