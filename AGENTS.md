# Compile Studio

A Claude skill for code-driven animated explainers. You give it checked data and a story, and it builds a short, scrubbable HTML animation where every number, word and timing lives in one config object. "You're not generating video. You're compiling it." For anyone who wants clear data explainers, with an optional MP4 route.

- **Live:** not deployed (a built example is `examples/compile-dont-generate.html`)
- **Code:** https://github.com/bright-kumedzro/compile-studio.git
- **Status:** Paused · last updated 2026-12-12 (last commit 2026-10-18)

## Run it
No install step. Open `examples/compile-dont-generate.html` in a browser.
- `scripts/build.sh` — rebuilds the example and packages `compile-studio.skill`.
- `scripts/sync-upstream.sh` — refreshes vendored upstream skills at pinned commits.
- Install as a Claude skill by linking the `compile-studio/` folder into `~/.claude/skills/` (see README, "Install").
- No env vars. The video route uses a pinned HyperFrames CLI (`0.8.116`).

## Where things live
- `compile-studio/` — the skill itself (this folder is what gets installed): `SKILL.md` (workflow, rules, module router), `assets/` (`timeline-core.js`, `timeline.js`, `template.html`), `references/`, `modules/`, `scripts/to-hyperframes.mjs`.
- `compile-studio/modules/` — optional modules: `taste`, `gsap`, `motion`, `lottie`, `hyperframes` (MP4), `remotion`, `sfx`, `footage`, `promo`.
- `examples/` — the built example. `compile-dont-generate.html` in the repo root is an untracked copy.
- `compile-studio.skill` — the packaged skill file.
- `README.md` — presets (`core`, `studio`, `web`, `video`, `full`), styles, and the table of sources.

## Rules for this project
- Vendored: `taste` and `gsap` (MIT), the sound library (CC0). Remotion skills are linked, not copied (no licence). `footage` and `promo` are pointers with warnings.
- Every vendored file was read for prompt injection, network calls and install steps before inclusion. Do the same for any new upstream file, and pin commits.
- Keep the core small: pure time helpers plus a browser player. Presets add modules; styles set art direction (`data`, `demo`, `one-take`, `hype`).
- Honest numbers only: explainers use checked data. Rules are in `references/motion-rules.md`.
- Plain language everywhere: docs, UI text, commit messages. No jargon or AI-sounding phrases.
- Security first: no network calls or install scripts from vendored code without review.
- Never commit secrets (.env files, tokens).

## Progress
### Done
- Engine, default five-scene template and a built example.
- Modules for the full article stack: GSAP, Motion, Lottie, HyperFrames video, Remotion port guide, sound effects.

### Next
- Nothing planned. Ideas: more example explainers; refresh vendored upstream skills with `scripts/sync-upstream.sh`.

## Keep this file current
When you finish a piece of work here, update **Progress** and the date in **Status**. Keep it short; old detail belongs in git history.
