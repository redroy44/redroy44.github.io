+++
title = "kache for Rust worktrees: fast new checkouts, slow edits"
description = "kache builds a new Rust worktree in 10 s instead of 27 s, but by default each edit after that takes 13 s instead of 4. What I measured and what I use."
date = 2026-12-10
draft = true

[taxonomies]
tags = ["rust", "git", "workflow"]
+++

A new git worktree of a Rust project starts with an empty `target/`, so the
first build compiles every dependency again. A compiler cache shared by all
worktrees fixes that: with [kache](https://github.com/kunobi-ninja/kache), a
new worktree of [rig](https://github.com/0xPlaygrounds/rig) builds in 10
seconds instead of 27. But with its default settings, every edit after that
takes 13 to 16 seconds instead of 4, because kache turns off cargo's
incremental compilation. Coding agents edit and rebuild all the time, so for
them that is the wrong trade. This post has the numbers and the one setting
that changes the trade.

<!-- more -->

## Why the copy is not enough

In the [worktrees post](@/blog/2026-12-03-git-worktrees/index.md) I copied
`target/` from the main checkout into each new worktree with worktrunk's
`copy-ignored` step. After the copy, cargo still compiled the workspace's own
crates again. Cargo decides whether a workspace crate is fresh from its path
and its file timestamps, and in a new worktree both are new. The dependencies
from the registry have the same path in every worktree (`~/.cargo/registry`),
so those came from the copy. Your own crates do not. In rig, `rig-core` alone
takes most of the build, so the copy saves only about a fifth of the time.

## What kache does

kache is a compiler cache. Cargo calls it in place of `rustc` (a
"rustc wrapper"), and it looks up the result of each compile by a hash of its
inputs: the compiler version and target, the crate's flags and features, the
contents of its source files and the contents of its dependencies. On a hit it
puts the stored output into `target/` and `rustc` does not run.

Two details make it fit worktrees:

- **Paths are not in the key.** Before hashing, kache replaces known roots
  (the workspace, Cargo home, the target directory) with fixed placeholders.
  The [docs](https://ninja.kunobi.com/docs/kache/how-it-works/cache-key) say
  this "allows equivalent worktrees and runners to share entries". So your own
  crates hit the cache in a new worktree too, which the copy could not do.
- **Restores don't copy bytes where they don't have to.** On APFS, btrfs and
  XFS with reflinks it clones the file. Where it can't clone, it hardlinks
  immutable outputs like `.rlib`, and copies the rest.

There are other compiler caches for Rust, sccache being the best known. I
haven't compared them; the
[kache comparison page](https://ninja.kunobi.com/docs/kache/getting-started/comparison)
gives its own view of the differences.

## Setup

I install it with mise, like the rest of my tools:

```toml
# ~/.config/mise/config.toml
[tools]
"cargo:kache" = "latest"
```

`kache init` then sets up the wrapper and a background daemon that keeps the
cache under its size limit. On my machine the Cargo part is four lines in the
user-level Cargo config, so it applies to every project:

```toml
# ~/.cargo/config.toml
[build]
rustc-wrapper = "kache"

[env]
HOST_CC = "kache cc"
HOST_CXX = "kache c++"
CC_KNOWN_WRAPPER_CUSTOM = "kache"
```

The `[env]` lines are for C and C++ code that build scripts compile with the
`cc` crate. To turn kache off for one command, set `KACHE_DISABLED=1`.

## The numbers

A debug `cargo build -p rig-core` (rig-core 0.47.1 at commit `8b9337d`,
rustc 1.100.0, kache 2.3.0, M1 Pro, 32 GB, APFS), with the default dev
profile, so incremental compilation is on. The kache cache already held
rig's dependencies. "Copy" means `wt step copy-ignored` from a main checkout
that was already built. An edit is one comment line added to
`rig-core/src/lib.rs`, the best case for incremental compilation.

Times are as cargo reports them. New-worktree times are the median of three
runs; edit times are the range over four or six edits in a row. The laptop was
busy during the runs, so differences of a second or two are noise. "kache
preserve" means the `preserve_incremental` setting described below.

| Setup                   | New worktree | Each edit |
| ----------------------- | ------------ | --------- |
| No kache, no copy       | 27 s         |           |
| No kache, copy          | 22 s         | 3.6–3.9 s |
| kache default, no copy  | 10 s         | 13–16 s   |
| kache default, copy     | 5 s          | 13–16 s   |
| kache preserve, no copy | 27 s         |           |
| kache preserve, copy    | 20 s         | 3.2–4.0 s |

With the default settings, kache serves every crate of a new worktree from
the cache, rig-core included, which is why the copy plus kache gets to 5
seconds. But kache can only cache the output of a whole-crate compile, and by
default the incremental state in `target/` was gone after each kache build.
Then each edit compiles rig-core from the start, 13 to 16 seconds, and stores
the result as one more 132 MiB cache entry, which is used again only if you
go back to exactly that source.

kache 2.3.0 has an adaptive mode, on by default, that is meant to switch a
crate to incremental compilation when you edit it again and again. In my runs
it never switched on for rig-core: six edits in a row were six full compiles.
I did not find out why.

## The setting I use

`preserve_incremental` forces the other side of the trade: kache leaves
crates that cargo compiles incrementally (your workspace crates in a dev
build) to `rustc` and keeps their incremental state. Dependencies still come
from the cache.

```toml
# ~/.config/kache/config.toml
[cache]
preserve_incremental = true
```

`KACHE_PRESERVE_INCREMENTAL=1` does the same for one shell. With it, edits
are as fast as without kache, and a new worktree is about as slow as with the
copy alone, because rig-core is compiled in full once per worktree and is the
longest step of the build. Each worktree also keeps its own incremental
state, 362 MB for rig-core, which is not a clone of anything.

An agent in a worktree edits and rebuilds many times, and a new worktree
happens once. So I take 4 seconds per edit over 10 seconds per new worktree.

## Where the default is right

Release builds have incremental compilation off by default, and many CI
setups set `CARGO_INCREMENTAL=0`. There the default is the right choice: with
incremental off, a new rig worktree built with kache in 7 to 10 seconds (7.0
to 7.3 s in one session, 9.1 to 9.6 s in a later one), against 16 seconds with
the copy and 23 seconds with neither. The worktree's `target/` was
442 MB according to `du`, but free disk space dropped by only 2 to 6 MB,
because the files were clones of the cache.

The same goes for a project where dependencies are most of the build. In rig,
one large workspace crate sets the pace, so serving the dependencies from the
cache barely shows in the wall time. I have not measured a project of the
other kind.

## What it costs

- **Disk for the cache itself.** By default the cache may use 5% of the disk,
  at least 5 GiB and at most 100 GiB. The daemon first removes entries for
  dependency versions that no longer appear in any `Cargo.lock`.
- **No gain on the first build.** A crate has to be compiled once before it
  can come from the cache. My one comparison with incremental off was 26
  seconds with kache and 25 without.
- **One more moving part** between cargo and `rustc`, as the table above
  shows. When a build does something strange, `KACHE_DISABLED=1` tells you
  quickly whether the cache is part of it, `kache explain <crate>` says why a
  crate missed, and `kache stats --full` lists the compiles kache passed
  through and why.

## Why not one shared target directory

Pointing every worktree at one `CARGO_TARGET_DIR` avoids both the copy and the
cache. But cargo locks the build directory, so the builds of parallel agents
wait for each other, and two branches with different sources keep replacing
each other's artifacts. I have not measured it; for one agent at a time it may
be enough.

## With worktrunk

Keep `target/` in the copy. With `preserve_incremental`, the copy is what
saves the dependency work for the build that follows, and on APFS it costs
almost nothing: half a second for rig. On a filesystem without reflinks it is
a full copy of `target/` per worktree, so weigh that against the disk.

One trap: worktrunk runs `post-start` hooks in the background. On a work
project with an 8.7 GB `target/`, the copy takes about two and a half
minutes, and a build that starts before it ends sees a half-copied
`target/`. I have not tested what cargo does then; I let the copy finish
first.

## Where to start

Install kache, run `kache init`, build a Rust project in two worktrees and run
`kache stats`. Then make a one-line change and time the rebuild with and
without `KACHE_PRESERVE_INCREMENTAL=1`. Which of the two numbers matters more
depends on how often you create a worktree and how often you edit in one.
