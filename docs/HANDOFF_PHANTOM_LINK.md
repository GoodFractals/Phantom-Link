# Handoff: Phantom Link v1.0

**Purpose:** let a fresh context resume or reference this project without re-reading the whole session. Phantom Link is shipped; this file records what is true, how we work, and what comes next.

## Shipped state

- **Release:** annotated tag `v1.0` at commit `b8ec881`; `main` was last pushed at `6177de9` when this file was written. All 41 tickets closed, including ticket 27.
- **Firmware:** two Pico 2 W boards, normal build, boot banner `phantom-link v1 5978530d`.
- **Release hashes** (also in `SHA256SUMS`, intentionally untracked):
  - `phantom_link_ap.uf2` = `809208F7ED6F9D86E2FFCCAE098E1F50B87DBC10E0991DF5D3B5BA2E2BFD9C8A`
  - `phantom_link_sta.uf2` = `B7F759DE1C1A736FB241DE01E484CB58429CCDDF443A7F9CAA75BBF82DB9077A`
- **Docs:** `docs/print/phantom-link-datasheet.pdf` (PL-DS-002) and `docs/print/phantom-link-test-report.pdf` (PL-TR-001), with HTML sources. README shows `[Active - v1.0]` and a gallery led by the garden hero shot, the bobby marquee close-up, and the printed system overview.
- **Evidence:** 24 h soak 288/288 cycles, 60 min untethered with 97,000+ frames, 18/18 host tests, `HOST VALIDATION: PASS`, TLA+ and Z3 checks, clean worktree rebuild with zero warnings.
- **Publication:** LinkedIn launch post is live with repo-root link; human-review offer published as PR #2. No human approval or findings are claimed.

## Working agreements

- `README.md` is user-owned. Edit only when explicitly asked.
- The user performs physical hardware steps; the assistant handles software, builds, flashing scripts, and verification.
- Do not overclaim: Phantom Link is not MAC-layer covert, range is environment-dependent, no battery-life or current spec, no human code review completed. Public claims must match the evidence ledger.
- User prefers plain language with few hyphens in public copy. "A homage" is intentional American usage.
- Pacing matters: easy / hard / easy / useful hard. Avoid burnout.

## Tooling and commands

- SDK: `PICO_SDK_PATH=C:\Users\Windows 10\.pico-sdk\sdk\2.3.1`
- Toolchain: prepend `C:\armtc\bin` to `PATH`; Ninja at `C:\Users\Windows 10\.pico-sdk\ninja\v1.13.2\ninja.exe`
- Build: `cmake --build C:\Users\Windows 10\OneDrive\Desktop\Phantom_Link\firmware\build`
- Host validation: `py -3 firmware\tests\validate_assets.py` → expect `HOST VALIDATION: PASS`
- Hands-free flash: `tools\flash_pico.ps1 -Board ap|sta -Flash`. It reboots each board into BOOTSEL via double-`B` CDC and matches UF2 by USB serial.
- Serial MCP can hold COM4/COM5 open; close its connections before direct PowerShell serial access or flashing.
- PDF regeneration: headless Chrome `--print-to-pdf` from the `docs/print/*.html` sources.
- OpenCode context window is set to 250k for `opencode/hy4-flash-free` in global config (changed for the next project; applies globally to this model).

## Lessons worth carrying forward

- TDD plus host validation plus formal checks plus long hardware soaks made the claims credible; keep that pattern.
- Publish the failures next to the wins. The 6 ft failure, unconfirmed 50 ft observation, and unmet 5 s boot target all strengthened the story.
- The user's pixel-level intent governs over old ticket wording.
- Do not build an elaborate test harness for a trivial visual issue; verify on the real build and move on.
- If a push is rejected because of GitHub-side edits, fetch and rebase. Never overwrite the user's remote changes.
- `docs/PHANTOM_LINK_DATASHEET.md` remains an untracked, user-owned draft; the published PDFs are the authoritative docs.

## Next project direction

User-stated: an **agentic based home server / NAS**, working name **Semblance** (confirm before using the name publicly). Scope is separate from Phantom Link. Desired pace: easy, hard, easy, then useful hard, with deliberate recovery between sprints.

## Workflow for the next project: Matt Pocock's 5 steps (exact)

The user explicitly wants this exact sequence, in order. Do not reorder or substitute similar skills.

**Step 0, prerequisite, once per new repo:** `/setup-matt-pocock-skills`. It configures the issue tracker, triage label vocabulary, and domain doc layout (`docs/agents/issue-tracker.md`, `docs/agents/domain.md`, `docs/agents/triage-labels.md`). `to-spec` and `to-tickets` explicitly tell you to run this if the tracker config is missing. The `triage` skill is installed, so the default five labels apply: `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`. For a solo project with no remote, **local markdown** issues under `.scratch/<feature>/issues/` is the recommended tracker; GitHub Issues also works if a GitHub remote is wired up.

1. `/grill-with-docs` — relentless interview that sharpens the plan and creates ADRs and `GLOSSARY.md` as it goes. It is a thin wrapper that calls the `grilling` and `domain-modeling` skills.
2. `/to-spec` — no interview; synthesize the conversation into a spec and publish it to the configured tracker with the `ready-for-agent` label. Must confirm test seams with the user before writing.
3. `/to-tickets` — note: the installed skill is plural, `to-tickets`, not `to-ticket`. Break the spec into tracer-bullet vertical slices with explicit blocking edges, quiz the user on granularity and edges, then publish one ticket per file/issue in dependency order. Work the frontier.
4. `/implement` — implement the work from the spec/tickets. It calls `tdd` at pre-agreed seams, runs typechecking and single test files regularly and the full suite once at the end, then calls `code-review`, then commits to the current branch.
5. `/code-review` — two-axis review of `git diff <fixed-point>...HEAD`: Standards (documented repo standards plus the Fowler smell baseline) and Spec (faithfulness to the originating spec). Runs in two parallel sub-agents with fresh contexts; reports axes separately.

All five engineering skills **and** `setup-matt-pocock-skills` have `disable-model-invocation: true`, so they are **user-invoked slash commands**; I cannot auto-trigger them. `code-review` is also model-invocable, but here it should be run as the explicit step 5. All are installed globally under `C:\Users\Windows 10\.config\opencode\skills\`.

**The opener is a briefing, not a trigger.** Typing it does not start any skill. After I've read the handoff, the user types each command in order:

1. `/setup-matt-pocock-skills` (once, before anything else; prompt-driven, expects the user's answers)
2. `/grill-with-docs`
3. `/to-spec`
4. `/to-tickets`
5. `/implement`
6. `/code-review`

**Fresh-session opener (use the absolute path so it works from any working directory):** "Read `C:\Users\Windows 10\OneDrive\Desktop\Phantom_Link\docs\HANDOFF_PHANTOM_LINK.md`. We are starting the agentic home server / NAS project (working name Semblance). Do not start any skills automatically; wait for me to type each slash command, beginning with `/setup-matt-pocock-skills`."
