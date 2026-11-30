# Post ideas

Format and status values: see `ideas/README.md`. This file is public.

## Brain, dispatcher, crew: a multi-agent coding workflow that survives context clears
- status: published
- post: /blog/brain-dispatcher-crew/
- added: 2026-11-26
- source: the author's claude-skills repo (brain, crew-dispatch, herdr-crew, ticket-groom, spec-review skills)
- claim: (candidate, not confirmed) In a multi-agent coding setup, most of the design is about what survives a context clear: hand off through files (brief, spec, queue, inbox), not through an agent's memory.
- reader: engineers already using Claude Code or similar agents at work who want to run more than one task at a time
- evidence: the skills themselves; the flow brain → queue.json → dispatcher → coordinator → crew (implementer + reviewer on a different vendor's model); the decision inbox that batches every crew's questions into one pass; the WIP limit that "counts the user's attention, not agents"; worktrunk worktrees with post-start hooks; Herdr tabs and panes as the control surface
- notes: Name Herdr and worktrunk; they are part of the story. Strip all employer data: repo and org names, the Jira prefix and ticket numbers, internal hosts, services and environment details. The workflow is the author's own. Companion post on the retro loop below; this one can mention it in one paragraph.

## Every review finding that comes back is a missing rule: a retro loop for agent crews
- status: raw
- added: 2026-11-26
- source: the pr-retro skill and its RETRO.md log in claude-skills
- claim: (candidate, not confirmed) Classify review findings by cause, log them per PR, and add a rule only when a class repeats; over N PRs that should show in fewer rounds per PR.
- reader: same as above, plus anyone tuning agent prompts or skills by hand
- evidence: RETRO.md so far has 4 PRs (rounds 2+1, 2+6, 1+2, 5+1). Not yet enough: rounds have not gone down. "Stale async continuation after reset" appeared x2 with no rule, then x6, and only then got a rule, which suggests the threshold for adding a rule was too slow.
- notes: Wait for 10-15 merged PRs. Then check whether classes stop recurring after their rule lands and whether rounds per PR fall. A negative result is still a post. Same stripping rules as above: ticket and PR numbers become "PR 1, PR 2…", no repo names.

## Git worktrees for parallel coding agents, and the files they don't copy
- status: drafting
- post: content/blog/2026-12-03-git-worktrees/index.md
- added: 2026-11-27
- source: the author's daily workflow: parallel agent tasks and reviewing colleagues' branches, with worktrunk
- claim: With agents doing the typing, the limit is how many branches you can have open at once. Worktrees remove that limit, and worktrunk's copy-ignored hook makes each new checkout usable right away.
- reader: engineers who know git branches but haven't used worktrees, especially ones starting to run coding agents
- evidence: plain git worktree commands; wt switch pr:N for reviews; .config/wt.toml with `wt step copy-ignored` in post-start; .worktreeinclude; reflink numbers from the worktrunk docs (to be replaced or backed by the author's own)
- notes: Release planned for the week of 2026-12-01. No PLACEHOLDERs left. Build numbers measured on rig-core 0.47.1 (single runs, busy laptop). Review flow, hook setup, copy timings and traps now come from the author's own sessions (employer names stripped). Followed by the kache post below.

## kache for Rust worktrees: fast new checkouts, slow edits
- status: drafting
- post: content/blog/2026-12-10-kache-rust-worktrees.md
- added: 2026-11-27
- source: the author's fix for slow Rust builds across many worktrees
- claim: kache makes a new Rust worktree fast (10 s vs 27 s on rig-core), but its default config drops incremental compilation, so each edit takes 13 s instead of 4. For agents that edit often, set preserve_incremental and keep copying target/.
- reader: Rust developers using worktrees, readers of the worktrees post
- evidence: rig-core 0.47.1 (commit 8b9337d) measured 2026-11-30 with default incremental (medians of 3, edit loops of 4) and with CARGO_INCREMENTAL=0; kache 2.3.0 source and docs; the author's ~/.cargo/config.toml and kache config
- notes: Short follow-up to the worktrees post, which ends by pointing here. NOT READY (2026-11-30): reviewed and fixes applied, but the author wants another look before publishing. Do not run /blog-publish on it until the author says so.

## Leaving nix-darwin for mise without breaking my Mac
- status: drafting
- post: content/blog/2026-11-27-leaving-nix-darwin-for-mise.md
- added: 2026-11-27
- source: the author's dotfiles repo: migration of one Mac from nix-darwin + home-manager to mise, Sep 2026 (HANDOFF.md, git log)
- claim: For a personal Mac, mise can replace nix-darwin: one readable mise.toml instead of a flake that breaks on updates, and you can switch in phases without losing the rollback path.
- reader: (proposed, not confirmed) a nix-darwin user tired of fixing the config after nix updates, who knows mise only as a version manager like asdf
- evidence: direnv workaround in the last nix commit (doCheck = false, fish test SIGKILLed in the build sandbox); a second machine's flake stopped evaluating after nix-darwin changed three options, error only said "open an issue"; five phases in the git log; dress rehearsal with a byte-identical store hash; traps: mas ordering silent skip, root-owned settings, sudo_local nix-store symlink, lockfile cwd trap
- takeaway: (proposed, not confirmed) move your own setup in phases and know the traps before you start
- notes: outline agreed 2026-11-27. Top 4 traps only. Claude Code angle = one paragraph. Leave out the machines still on nix.
