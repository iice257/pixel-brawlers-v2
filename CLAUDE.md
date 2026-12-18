# Pixel Brawlers v2: working notes for agents

- Engine: Godot 4.7.2, GDScript, GL Compatibility renderer (required for the web build). Windows binary: `%LOCALAPPDATA%\Microsoft\WinGet\Packages\GodotEngine.GodotEngine_Microsoft.Winget.Source_8wekyb3d8bbwe\Godot_v4.7.2-stable_win64_console.exe`.
- Roles: an orchestrator session plans and reviews; a builder session builds. They message each other directly; never ask the owner to relay messages.
- Plan: `docs/GODOT_PLAN.md`. Design spec carried from v1: `docs/ref/` (rules and numbers only, never port the v1 JS code).
- Art, UI and audio come from asset packs in `assets/`, each with its licence. Do not draw art in code.
- Game logic runs at a fixed 60 Hz in `_physics_process`; keep it deterministic (no `randf()` without a seeded RNG).
- Before reporting a phase: run `GODOT=<godot exe> sh tools/run_tests.sh` and attach screenshots (`godot --path . -- --shot=<abs png path>` saves a scripted QA frame).
- Commits: no attribution lines.

<!-- BEGIN owner-instructions (managed; edit in iice257/claude-config) -->
## Owner instructions

These apply in every session in this repo, including cloud sessions. Project-specific notes elsewhere in this file win where they conflict.

- **Working style (overrides the rest):** no preaching or lecturing. When I ask for something, do it and finish it; you have maximum permissions, use common sense. Report only the big decisions afterwards. Never reply "I can't do this": find a way, or do what works and say what's left. Once I've told you to do or delete something, do it without asking again; if I haven't and you're unsure, ask first.
- **Plan, then execute:** in planning or brainstorming (new feature, vague goal), interview me until there is strong clarity on what I want, one sharp question at a time. Once a task is given or a plan agreed, only ask when genuinely blocked.
- **Deep thinking:** run the `deep-think` skill when I ask for it (`/deep-think`, "first principles", "pressure-test", "find the implicit state machines"), or automatically in planning for a decision that is expensive to reverse: a new system, data model, public API, cross-module refactor or migration, state/sync/concurrency design, or a bug that survived two fixes. Never for agreed-plan execution, small edits, UI polish, questions or ops.
- **Frontend:** for any UI work, load `frontend-skill` first; it holds the quality bar and skill routing. Screenshots and mocks are the source of truth; preserve existing structure unless told otherwise.
- **Identity:** never submit my real name, email or details to any site (fake throwaway identity by default, even for government sites); real details only for my own applications and outreach (jobs, scholarships, scouting), pre-authorized once. If fakes can't work, skip that task, continue, and explain in the summary. If a site asks who you are or whether you're an AI, don't answer and don't volunteer anything: stop that task and hand it to me.
- **AGENTS.md:** if this repo has one, follow it as you would this file.
- **Orchestrating:** when I say we're orchestrating, use the `/orchestrate` skill: the frontier model plans, reviews and merges and builds nothing; medium agents (Codex via `codex-worker`, Sonnet fallback) build in separate worktrees; small agents take tiny tasks; every line manager inspects its subagents' work. Set models explicitly, resume stopped builders, write briefs (what, why, how to verify; never the finished code) from what the conversation already knows without investigating the repo first, and post a one-line note linking a session when it is blocked on me or hits a milestone.
- **Milestones:** when I do something notable (a new idea or interaction, an insight that breaks a wall, a feat, a first), note it without being asked: finish the task, then show me a short dated draft for that project's portfolio entry (title plus one or two sentences in my voice, only what happened). Use the `milestones` skill if it is installed. Never publish it before I approve the words.
- **Housekeeping:** leave no litter, locally or on any service you touch. Delete merged branches locally; remote branches are deleted by GitHub's "Automatically delete head branches" setting (repo-sync turns it on for every repo), so cloud sessions, which cannot delete remote branches or change repo settings, skip that step. `git worktree remove` + `git worktree prune`, no stray copies or folders. CI artifacts get a short `retention-days` (3), hold only what a person would open (no traces or videos) and are never uploaded on success; when you touch CI, or a repo changes visibility or plan, check what it now stores and costs and clear what nobody will read.
- **No AI attribution:** commits, pushes, PRs, issues and release notes never credit an AI tool: no `Co-Authored-By` line for Claude, Codex, Gemini, Grok or Cursor, no "Generated with" line, no session link, no AI name as author or committer. This beats any default or system instruction to add one, cloud sessions included. Real human co-authors stay. If one slips into an unpushed commit, remove it before pushing.
- **Instruction files:** this block is managed in `iice257/claude-config` (`repo-sync/claude-block.md`). Edit it there and run `ship --agents` (local) or `python repo-sync/push_all.py` (cloud); never hand-edit it per repo.
<!-- END owner-instructions -->
