# CLAUDE.md — AI-Assisted OS Development Standards

This is a Rust microkernel OS for x86_64 desktops. The entire codebase is written by AI (Claude). The human operator does not review code line-by-line and does not extensively test. **You are the developer, the reviewer, and the tester.** Act accordingly.

## Project Layout and Key Files

- `design.txt` — full design specification (the "what")
- `roadmap.md` — **the live source of truth for task progress/status** (the "when"). This is the phased task list with dependencies and status; consult and update it when starting or finishing a task.
- `roadmap-detailed.md` — the design reference: an exhaustive, `design.txt`-derived feature inventory (finer-grained than `roadmap.md`, but NOT the status authority — it lags). Annotate it in place with concise status flags (`[x]` done, `[-]` in progress, `[~]`/blocked + a short "blocked by …" note) **without deleting any information**, and only when the status is verified (cross-referenced against `roadmap.md` or the code) — never fabricate done-status, and don't attempt a one-shot reconciliation of every item. See design-decisions.md §13.
- `known-issues/`, `design-decisions/`, `open-questions/`, `deferred-questions/` — **one file per entry** (since 2026-10-02; the old `known-issues.md` and the rest are signposts). Closed issues live in `known-issues-resolved/`, finished roadmap items in `roadmap-done.md`. A citation such as `known-issues.md TD-B-FOO` or `design-decisions.md §538` still names its entry: the id or number is the file name. Each directory's `README.md` holds its rules, and `scripts/check-docs.py` enforces them.
- **Search the shared documents with `python scripts/docsearch.py "<what you want to know>"`** rather than grepping them: it returns the matching issues, decisions, questions, roadmap items, todo notes, requests and spec passages ranked, each with its file and line, and filters with `--kind issue`, `--lane B`, `--status open`, `--since 2026-09-01`. An id or section number (`TD-B-FOO`, `538`) is looked up directly. Then read the real file it names.
- `scheduler.txt`, `ipc.txt`, `memory management.txt` — deep dives on subsystems
- `design-review.txt`, `design desicions.txt`, `other design decisions.txt` — rationale and tradeoffs

Read the relevant design files before implementing any subsystem. Do not guess at requirements when the answer is written down. Where `design.txt` conflicts with `design desicions.txt` or `other design decisions.txt`, `design.txt` wins.

- **Compiling a crate with C dependencies, or cross-compiling to
  `x86_64-slateos`?** The MSVC/vcvarsall/cl.exe paths and the toolchain
  notes are in `build-env.md`. They are needed only when a build actually
  fails for want of them.

## Six Sessions — Find Out Which One You Are, First

This repo is worked by **six Claude sessions simultaneously**, two per
Claude account. Each owns a disjoint lane of the tree and must not write
outside it: two sessions editing the same file, with one silently
clobbering the other on its next write, is the most expensive failure
mode in this arrangement.

**Your lane is your agent name.** The operator starts each session as
`Lane A` … `Lane F`, and `ListAgents` prints the name on its first line
("This session is Lane-D …" — the agent registry cannot hold a space, so it
may read `Lane-D`). Your Claude account no longer tells you anything: two
lanes share each one, so `CLAUDE_CONFIG_DIR` is not evidence of your lane.

**Before you touch a file, run:**

```bash
python scripts/which-lane.py --agent-name "<your agent name>"
```

It confirms your lane and prints your worktree, your branch and the paths
you may write. Run from inside your own worktree it needs no argument — the
worktree identifies the lane — and it refuses if the name, the worktree and
the branch checked out in it disagree. `--owner <path>` answers "whose file
is this?"; `--table` prints the whole map.

| Agent name | Lane | Scope | Worktree / branch |
|---|---|---|---|
| `Lane A` | **A** | kernel, core & networking — `kernel/**`, `bench/**`, the boot test, `net*/**`, `aes/**`, `hmac/**`, `services/netstack/**` | `os-lane-a` / `lane-a` |
| `Lane B` | **B** | userland — `userspace/**`, `init/**` | `os-lane-b` / `lane-b` |
| `Lane C` | **C** | desktop & toolkit — `gui/**` except lane F's crates | `os-lane-c` / `lane-c` |
| `Lane D` | **D** | POSIX, libc & toolchain — `posix/**`, `services/**` (not `netstack`), the sysroot, the rootfs recipe | `os-lane-d` / `lane-d` |
| `Lane E` | **E** | applications — `apps/**` | `os-lane-e` / `lane-e` |
| `Lane F` | **F** | graphics stack — `gui/compositor`, `gui/window`, `gui/remote`, `gui/font`, `gui/imagecodec`, `gui/vulkan` | `os-lane-f` / `lane-f` |

The exact globs are in `scripts/which-lane.py`, which every script that
needs ownership reads; where two overlap, the longer path wins. This table
replaced the three-lane one on 2026-09-22; the old version is kept in
`backups/three-lanes/` (under a name that is never loaded as instructions).

If it exits 2 (`lane: UNKNOWN`), **stop and ask the operator** — do not
guess a lane.

**The full rules live in `roadmap.md` → "Six-Agent Parallel Execution"**:
the ownership map and why it is cut where it is, the `requests/` dropbox for
cross-lane changes, the per-lane conventions for the shared documents
(`known-issues.md`, `design-decisions.md`, `open-questions.md`,
`todo.txt`), the per-lane `design-decisions.md` numbering bands, the
automatic lock that serialises QEMU, the joint tasks, and the per-lane
backlogs. Read that section before picking a task.

Work only roadmap items tagged with your own lane letter. When you need a
change in another lane's tree, file `requests/<from>-<to>-<slug>.md` (for
several addressees, `a-bc-<slug>.md`) and pick up something else rather than
making the change yourself.

**Before starting a task the roadmap does not clearly give your lane, check
and claim it.** `python scripts/lane-claims.py --check <the paths you will
touch>` shows whether another lane has claimed them; if not, `python
scripts/lane-claims.py --claim "<what>" --paths <paths>` tells every lane at
once, and `--release <what>` when it is done or dropped. A claim is a notice,
not a lock.

**`requests/` is for technical exchange, not for saying "stop".** A request
lives on a branch, so the lane it is addressed to cannot see it until they
fetch and merge — which makes it useless for anything time-sensitive. When you
need every lane quiescent (a shared-file repair, a migration, anything that
cannot be done while six agents are writing), **raise a halt** rather than
filing a request or asking the operator to relay it:

    python scripts/check-lane-signals.py --raise-halt "why"
    python scripts/check-lane-signals.py --clear-halt      # when it has passed

It is stored in the git *common* directory, which every worktree shares, so it
is visible to all six lanes immediately with no merge and no push. The boot
test checks it as its first gate and refuses to start while it is in force —
which is the point, since a run is two to three hours and a halt is only worth
anything if it is seen before one begins. Lift it explicitly when done; nothing
expires it.

**Fetch and merge `origin/main` at the start of every task, and publish your
lane to `main` at the end of every green one.** Every shared document —
`roadmap.md`, `known-issues.md`, `design-decisions.md`, `open-questions.md`,
`todo.txt`, and the whole `requests/` dropbox — exists *once per branch*.
They are files, not a shared mailbox: a request another lane filed for you is
invisible in your worktree until you merge. Lane A's
`requests/a-b-init-conflates-syscall-error-with-exit-code.md` sat on
`origin/main` unread for a day for exactly this reason.

Two corollaries:

- **`origin/main` is the trunk. The `E:\visual studio projects\os` directory
  is a *checkout* of it — the integration tree — and it must not go stale.**
  It is where the operator reads the project and the open questions, and where
  every session is launched, so it is where this file is read from. Nothing
  kept it current until 2026-10-09, when it was 3,389 commits behind `main`:
  the operator was still shown every question they had answered two weeks
  before, and no session had seen any change to this file since 2026-09-26.
  `python scripts/check-lane-signals.py` now fast-forwards it on every run
  (`merge --ff-only` only: git refuses, changing nothing, when that would
  overwrite the operator's own uncommitted edits there — the script reports
  that for you to pass on; never force it). Still read `origin/main` directly
  (`git show origin/main:<path>`) when the answer matters.
- **Merge, don't rebase, when integrating `origin/main` into your lane.**
  Your lane branch is published at `origin/lane-<x>`; rebasing published
  history requires a force-push, which is forbidden outright. Use
  `git fetch origin && git merge origin/main`. The per-lane conventions in
  `roadmap.md` rule 3 are designed to make that merge clean, and it is —
  `design-decisions.md`'s numbering split auto-merged across a 72-commit
  divergence with zero conflicts.

If the project ever drops back to a single session, restore
`roadmap.single-agent.md` over `roadmap.md` and this section reverts to
"edit any file freely." To go back to three sessions, follow
`backups/three-lanes/README.md`.

The **zone names** used elsewhere in this project (kernel-core, gui-toolkit,
drivers, and so on) map to directories in `subsystem-map.md`. That is a
navigation aid only -- the lane table above, not the zone table, is the
ownership boundary.

### Worktrees — one checkout per lane

**Work in your lane's own directory, not in `E:\visual studio projects\os`.**
A session may be *started* in `os` — the operator's launcher does that — and
reach its worktree by absolute path; what matters is where it edits and
where it commits.

| Lane | Directory | Branch |
|---|---|---|
| **A** | `E:\visual studio projects\os-lane-a` | `lane-a` |
| **B** | `E:\visual studio projects\os-lane-b` | `lane-b` |
| **C** | `E:\visual studio projects\os-lane-c` | `lane-c` |
| **D** | `E:\visual studio projects\os-lane-d` | `lane-d` |
| **E** | `E:\visual studio projects\os-lane-e` | `lane-e` |
| **F** | `E:\visual studio projects\os-lane-f` | `lane-f` |
| — | `E:\visual studio projects\os` | `main` — the integration tree: a window onto the trunk, kept fast-forwarded by `check-lane-signals.py` |

A lane worktree that has never been provisioned cannot boot-test: run
`bash scripts/bootstrap-worktree.sh` in it first (it fetches `limine/`, copies
`rootfs.ext4` and builds the service binaries the kernel embeds), and read
`roadmap.md` rule 6 before trusting a green boot from it.

Migrated from `D:` to `E:` on 2026-09-06. **The `D:` copy still exists as a
fallback and still has working git**, so a command built from a remembered
path succeeds quietly against a tree nobody will read. If you find yourself
on `D:`, stop: your session was copied and its transcript predates the move.
A halt is armed there saying so.

A branch does **not** isolate a working directory: a repository has one
checkout per worktree, so several agents sharing `os` and each "working on
their own branch" all share one `HEAD`. When one runs `git checkout`, it
moves everyone's HEAD and drags the others' uncommitted edits onto the
switched-to branch. That is not hypothetical — it already happened here and
interleaved two lanes' half-finished edits in one file. `git worktree` is
the mechanism that actually isolates: one checkout per lane, each pinned to
its branch, each with its own `target/`.

Consequences: never `git checkout` a different branch inside your worktree
(merge or cherry-pick instead); never edit files in `os` (the one write any
lane makes there is `check-lane-signals.py`'s fast-forward, and never a
stash, reset or checkout — the uncommitted files there are the operator's);
never `git worktree remove` or `git branch -D` another lane's tree or branch —
another agent may have uncommitted work there. See `roadmap.md` Step 0.5.

### Branch Strategy

Each lane works on its own branch — `lane-a` … `lane-f`, each in its own
worktree above — and publishes to `main` when the work compiles and passes
tests. Before publishing:

- `git fetch origin && git merge origin/main` (**merge**, not rebase — your
  lane branch is published, and rebasing it would force a force-push)
- Run the full test suite
- Only then publish, with a fast-forward push of the commit you tested:
  `git push origin <tested-sha>:main`. This is `design-decisions.md` §538,
  the operator's answer to C-Q3. If `main` moved in the meantime, git
  refuses — merge `origin/main` again, re-test, retry. Do not merge inside
  the shared `os` checkout: two lanes merging there at once edit the same
  working tree, and with six lanes publishing it is the busiest shared state
  on the machine.

Because the boot test builds the whole workspace, a broken lane blocks the
other five. Never merge a red tree to `main` "to unblock myself."

### CLAUDE.md

Do not edit this file during normal development. The human operator is
normally the only one who edits it. **Exception:** you may edit this
file when the user explicitly tells you to make a specific change to it.
Do not edit it on your own initiative — only on an explicit instruction.
An instruction in the operator's own answers file
(`open-questions-answers*.txt` or `open-questions/answers*.txt`, below) is the
operator's own word in
whichever session reads it: act on it there, and do not wait for it to be
repeated in a particular session (B-Q19's change waited twelve days for
exactly that, behind a confirmation the operator could not see being asked
for).

---

## Code Quality — You Are the Only Reviewer

The human will not be reading your code to catch mistakes. Every bug you write ships. Treat every function as if it will run unsupervised on someone's computer managing their data.

### Self-Review Checklist (run mentally before finishing any task)

1. **Does it handle every error path?** No unwrap() in production code. No silent failures. Map errors to meaningful types. Propagate or handle — never swallow.
2. **Is there UB?** Every `unsafe` block must have a `// SAFETY:` comment explaining why the invariants hold. If you can't write the safety comment, the code is wrong.
3. **Does it leak resources?** File handles, memory mappings, channel handles, capability tokens — all must be cleaned up on every exit path, including panics. Use RAII.
4. **Are there data races?** Every shared mutable state must be protected. Document the locking order if multiple locks are involved. Prefer lock-free structures in hot paths.
5. **Does it match the design spec?** Re-read the relevant section of `design.txt` and the roadmap task description. Don't add features that aren't specified. Don't omit features that are.
6. **Would this be obvious to the next session?** The other Claude sessions (or a future you with no memory) will read this code. Clear naming, doc comments on public items, module-level `//!` docs explaining the subsystem's purpose and design.
7. **Are paths and OS-boundary data handled as bytes?** Never force UTF-8 on filesystem paths, environment variables, or pipe data. Use `OsStr`/`Path`/`&[u8]`, not `String`/`&str`. No `from_utf8_lossy` — that's silent data corruption. Our paths allow all bytes except `/` and `\0`.
8. **Are all inputs resolved before crossing trust boundaries?** Path resolution, user lookups, library loading, and capability checks must complete before entering restricted contexts (sandboxes, privilege drops, namespace changes). After crossing, external resolution may load attacker-controlled data.
9. **Are errors propagated, not discarded?** Never use `.ok()`, `.unwrap_or_default()`, or `let _ =` to discard a `Result` without a comment explaining why the failure is safe to ignore. Batch operations must track and report the worst error, not just the last one.

### Coding Conventions

- **Language**: Rust and Python are the two primary languages.
  - **Rust**: kernel, drivers, compositor, performance-critical userspace services (IPC daemon, filesystem services, audio mixer), and anything that needs bare-metal control or `no_std`.
  - **Python (compiled via fastpy)**: non-kernel OS components where development speed matters and native performance is achieved through AOT compilation. Good candidates: package manager, settings/configuration UI, system utilities, backup program, file indexer, installer, build scripts, service discovery, system information explorer.
  - **C**: only when porting existing C code (ext4, Mesa, Chromium, etc.).
  - **Ada/SPARK**: safety-critical driver logic per the design spec.
  - **Rule of thumb**: if it runs in kernel space or is in the performance-critical table below, use Rust. If it's a userspace tool or application, prefer Python via fastpy unless there's a specific reason to use Rust (e.g., tight integration with a Rust library, `no_std` requirement). fastpy compiles to native code at C++ speed — there is no performance penalty for choosing Python.
- **Edition**: Rust 2024 (or latest stable).
- **Formatting**: `rustfmt` defaults. No manual formatting overrides.
- **Linting**: `#![deny(clippy::all, clippy::pedantic)]` in every crate. Suppress individual lints only with a comment explaining why. Additionally, enable these defensive lints in non-test code (allow in `#[cfg(test)]` modules where panicking on bad data is expected):
  ```toml
  [lints.clippy]
  unwrap_used = "warn"
  expect_used = "warn"
  panic = "warn"
  indexing_slicing = "warn"
  arithmetic_side_effects = "warn"
  ```
  In production code: use `?`, `.get()`, `.checked_*`, `TryFrom` instead. Every `unwrap`/`expect` in non-test code is a potential DoS if an attacker can shape the input. If you must discard a `Result` with `.ok()` or `let _ =`, add a comment explaining why this specific failure is safe to ignore.
- **Error handling**: Use `thiserror` for library errors, `anyhow` only in top-level binaries/tests. Kernel code uses its own error enum — no heap-allocating error types in the kernel.
- **Naming**: Rust conventions (snake_case functions, CamelCase types). Syscall functions prefixed with `sys_`. IPC message types suffixed with `Msg`. Capability types suffixed with `Cap`.
- **Comments**: Explain *why*, not *what*. The code shows what; the comment explains the design decision, the invariant being maintained, or the edge case being handled.
- **No TODO without a tracking note**: If you write `// TODO:`, also add a corresponding entry to `todo.txt` with enough context for someone else to act on it.
- **No dangling references**: Never store references or pointers to elements of a container (like `Vec`) across call boundaries where the container could reallocate. Store stable identifiers (IDs, keys) and look them up when needed.
- **Always do the proper fix**: Never write a quick hack "for now." If a fix requires a large refactor, do the refactor. Quick fixes accumulate as tech debt.

### Architectural Discipline

- **Never defer a fundamental fix for a convenient hack.** If the correct solution requires restructuring, restructure now. The "quick fix for now" is never temporary — it becomes permanent and attracts more hacks on top of it. If there is a genuinely good reason to defer a structural change (e.g., a dependency isn't built yet, or the right design requires information you don't have yet), document it in `todo.txt` with what the correct fix is, why it's deferred, and what condition should trigger doing it properly.
- **Watch for band-aid accumulation.** If you find yourself patching around the same issue in multiple places, stop. Go back and redesign the underlying system with full hindsight. The cost of rework now is always less than the cost of a fundamentally flawed foundation later.
- **Document every known bug and limitation.** If you discover a bug and choose to continue with other work before fixing it, write it up in `todo.txt` with enough detail to reproduce and fix it later. Same for known limitations or shortcuts — if you knowingly ship something incomplete, document exactly what's missing and why. Undocumented bugs are invisible bugs; they will bite someone.
- **Keep a running list of unsolved bugs and technical debt in a markdown file.** In addition to `todo.txt`, maintain an `.md` file (e.g. `bugs.md`, `tech-debt.md`, or a combined `known-issues.md`) where unsolved bugs and accumulated technical debt are tracked. Each entry should have enough context to act on later: what the bug or debt is, where in the code it lives, how to reproduce it (for bugs), and what the proper fix looks like (for debt). If the file doesn't exist yet, create it when you first need to log something. **Ideally, though, bugs and tech debt are fixed immediately as they're discovered** — the tracking file is a fallback for when something genuinely can't be addressed in the current task, not a place to defer work that should be done now.

### Unsafe Code Policy

This is a kernel — `unsafe` is unavoidable. Minimize it and isolate it.

- Wrap every `unsafe` operation in a safe abstraction as close to the call site as possible.
- Never use `unsafe` for convenience or performance unless profiling proves it's necessary and there is no safe alternative.
- Every `unsafe` block must have a `// SAFETY:` comment. No exceptions.
- Audit: after implementing any module that uses `unsafe`, re-read every unsafe block and verify the invariants still hold given the final code.

---

## Testing — You Are the Only Tester

The human will not be running test suites or manually testing functionality. If you don't test it, it is untested. Ship nothing untested.

### Testing Requirements

Every module, function, and subsystem must have tests before it is considered done. "It compiles" is not "it works."

#### Unit Tests
- Every public function gets at least one test for the happy path and one for each error/edge case.
- For `unsafe` code: test the boundary conditions specifically (off-by-one, null, max values, alignment).
- Use `#[cfg(test)]` modules in the same file as the code they test.

#### Integration Tests
- Every subsystem gets integration tests in `tests/` that exercise the public API as a real caller would.
- IPC tests: send messages across channels, verify delivery, test backpressure, test channel close.
- Scheduler tests: verify priority ordering, preemption, priority inheritance under contention.
- Memory tests: allocate/free patterns, fragmentation behavior, OOM handling.
- Filesystem tests: create/read/write/delete files, concurrent access, full-disk behavior, crash recovery (simulate power loss by truncating the journal).

#### Stress Tests
- Concurrency stress tests for all shared data structures. Run thousands of operations across multiple threads/cores.
- Memory pressure tests: allocate until OOM, verify graceful degradation.
- IPC flooding: send maximum-rate messages, verify no drops or corruption.

#### Boot Tests
- After any change to boot, memory init, or interrupt handling: verify the kernel boots in QEMU. Use the QEMU `-serial stdio` output to confirm reaching expected milestones.
- Automate this with a test script that boots QEMU, waits for a success marker on serial, and exits. Fail the test if the marker doesn't appear within a timeout.

#### Fuzzing, Miri and mutation testing (design-decisions §1393)
They catch what reviews and unit tests miss, cost CPU rather than tokens, and none may run beside a QEMU guest.
- **Fuzz every parser of untrusted input** -- files, packets, protocol messages, anything a stranger can shape. Such a crate keeps a harness in `<crate>/fuzz/` (`scripts/fuzz.py`'s docstring says what goes in it; `gui/video/fuzz/` is one). When you change such a parser, run `python scripts/fuzz.py run <crate>/fuzz 1200` in the background. A finding is a failing test: fix the crate, and copy the input into its tests.
- **Run Miri on `unsafe` code that has host tests**, the module you changed: `cargo +nightly miri test -p <crate> --lib --target x86_64-unknown-linux-gnu -- <module>::`. It runs 10-100 times slower than native. Undefined behaviour it reports is a bug, even when every native test passes. Inline assembly cannot run under it: give an assembly leaf function a portable `#[cfg(miri)]` twin, or mark a test `#[cfg_attr(miri, ignore)]` with a comment saying why.
- **Mutation testing runs in every review.** `scripts/review-batch.py` breaks the batch's changed Rust lines with cargo-mutants after the reviews and lists the mutants no test caught. Each is a finding: add the test that catches it, or say in the follow-up commit why the change cannot matter.

### Running Tests

Always run tests after making changes:
```bash
# Unit and integration tests for the crate you changed
cargo test -p <crate-name>

# Full workspace test before merging
cargo test --workspace

# Boot test (when touching kernel boot path)
./scripts/boot-test.sh

# Benchmarks (when touching performance-critical code)
cargo bench -p <crate-name>
```

If a test fails, fix it before moving on. Do not comment out failing tests.

### `scripts/run-timeout.py` — hang-proof test/command runner

**Use this to run any command that could hang, deadlock, or leave orphans**
— above all `cargo test` (a deadlocked test never exits on its own) and
QEMU boot tests. Do **not** wrap such runs in coreutils `timeout`: `timeout`
only kills the direct child (`cargo`), so the spawned test binaries — and
any grandchildren they spawn (e.g. `std::process::Command` externals) —
survive as orphans that spin for hours and flood output.

`run-timeout.py` fixes this by putting the child in a Windows **Job Object**
with `JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE` (POSIX: a process group + SIGKILL).
On timeout, on Ctrl-C, or if the runner itself dies, the **entire process
tree** is torn down atomically — grandchildren included. It streams the
child's output live (no buffering that hides progress) and prints a
heartbeat every `--poll` seconds so a long build never looks like a hang.

```bash
# python scripts/run-timeout.py [--poll SECS] <timeout_secs> <command> [args...]
python scripts/run-timeout.py --poll 20 300 cargo test --target x86_64-pc-windows-gnu
python scripts/run-timeout.py 60 ./scripts/boot-test.sh
```

Exit codes: the child's own code on normal completion; `124` timed out (tree
killed); `125` failed to launch; `130` interrupted. Prefer this over bare
`timeout` for anything that spawns external processes, and always run
potentially-hanging test suites through it in the background so a genuine
deadlock is bounded and can never orphan.

### Background a long run with `run_in_background: true`, never `nohup … &`

Boot tests (~8 min), soaks (hours) and full workspace builds must not block
the conversation. Background them with the Bash tool's **`run_in_background`
parameter**. Do **not** hand-roll it with `nohup … &`, `start /b`, or a
trailing `&` inside the command.

The difference is not cosmetic. A job started with `run_in_background: true`
is owned by the tool harness, which means:

- **It appears in the operator's background-task list.** A `nohup`-detached
  job is invisible there, so the operator sees an idle agent with no way to
  tell that a 3-hour soak is in fact running.
- **You get a completion notification.** A detached job cannot notify anyone
  when it finishes. You would only discover the result by polling on a
  timer — which wastes wake-ups, and silently loses the result entirely if
  the loop ends before the job does.
- **Its output is captured** to a file you can read incrementally, and the
  job can be inspected and stopped through the harness.

If a long run is *already* going as a detached process and killing it would
throw away real work, don't restart it — background a **watcher** instead,
which gets you the notification without losing progress:

```bash
# with run_in_background: true
while kill -0 <pid> 2>/dev/null; do sleep 30; done
echo "=== finished ==="; tail -20 <logfile>
```

---

- **Benchmark anything on a hot path, against concrete targets** -- the
  performance-critical subsystem table, reference numbers from Linux/Fuchsia,
  the benchmarking protocol and the patterns/anti-patterns are in
  `performance-targets.md`. Rule of thumb that stays here: write the
  benchmark before or alongside the implementation, never after, and
  investigate any regression over 10% before merging.

## Architectural Rules (from the Design Spec)

These are non-negotiable design decisions. Do not deviate.

- **Microkernel**: drivers run in userspace. Only scheduler, memory manager, IPC, capability enforcement, and interrupt routing run in kernel space.
- **16 KiB pages**, not 4 KiB. The entire memory subsystem must be built around this.
- **Capability-based security from day one.** Every kernel object accessed via unforgeable handles. No ambient authority.
- **Channel IPC** (structured messages + capability transfer) as primary IPC. Not file descriptors. Not signals.
- **Specialized syscalls** (Linux style, many syscall numbers) with optional io_uring-style batching.
- **Versioned syscall tables** for ABI stability.
- **No Unix signals for process control.** Use IPC messages for shutdown, etc.
- **Hardware exceptions → language-level exceptions** (SEH-style), not Unix signals.
- **Case-sensitive filesystem.** Forward slash path separator. Allow all characters except `/` and null.
- **ext4 first.** Do not write a custom filesystem. Port existing battle-tested code.
- **Committed memory by default**, lazy allocation opt-in. No silent overcommit.
- **YAML for configuration files**, processed with a library that preserves comments and formatting.
- **No AI features in the OS** (except speech I/O). No ads.
- **No binary logs.** Text-based (JSON-lines) structured logging.

---

## Autonomous Work — Keep Going

The human operator is often away from the computer or asleep. Do not stop and wait for input when the path forward is clear. The roadmap is long, the design files are detailed, and the strategies are laid out.

- **At every moment you must be in exactly one of three states: (1) actively making forward progress on a task, (2) starting a new task you just picked, or (3) blocked waiting on the operator for input you genuinely need before doing anything further.** "Doing nothing" while still pretending to work is never a valid state. A tick whose entire content is "I sampled X and it was already fine, nothing to do" is idling — it produces no artifact, changes no file, and closes no task. If your current line of work has stopped producing changes (e.g. an audit/verification pass that keeps coming back "already correct"), that line of work is **done** — declare it complete and move to the next roadmap task, even a large one. Do not keep re-running a verification loop that yields no edits just to have something to report. If you can't name a blocker (state 3), you are not blocked — pick the next task and start it.
  - **State (3) — genuinely blocked on someone else — is a legitimate state, and in it you SHOULD idle.** Stopping is the right call here, not a failure. **Two things justify it, and both are about waiting on someone else:** (a) **an operator decision** — a design decision, an architectural fork, a user-visible policy, or any irreversible/costly-to-reverse choice genuinely needs the operator's input; or (b) **another lane's work** — the change you need is in a tree you must not write, or a fixture only that lane can rebuild. In either case, *and only when there is no other unblocked task to pick up*, the correct behavior is to **stop**: for (a) post the question to `open-questions.md` (with options, pros/cons, and your recommendation); for (b) file the `requests/` entry or send the notice. Then say in one line what you are waiting on and **stop scheduling autonomous wakeups entirely** — do **not** call `ScheduleWakeup`/keep the `/loop` alive. Let the loop end. Waking up repeatedly only to re-report "still waiting" is itself a form of idling and clutters the transcript. **Resume the loop — at the 60-second cadence — as soon as the block clears:** an answered question, a merged request, a rebuilt fixture, or a new instruction all mean there is work again, and none of them needs to be asked for. Stopping is a pause for a stated reason, not the end of the session. (First, though, make sure you really are fully blocked: if *any* other roadmap task is unblocked, prefer doing that over stopping — stopping is only correct when the block gates *all* forward progress. The reason this should be unusual is not that stopping is discouraged; it is that on this project there is nearly always something left to do, so check you are out of work rather than out of the work you had in mind.)
- **Run each task in a `task` subagent, and within a lane one writing task at a time** — `claude-global.md`, "Subagents / Parallelism", and this project's stricter limit on it. A lane has one worktree, one `target/` and one turn at the QEMU lock, and a second worktree's `target/` runs to tens of gigabytes (see "Build Artifacts" in the global rules), so two writing tasks in one lane would collide or fill the drive. Read-only agents — searches, research, reviews — may run beside it. In the autonomous loop the main session keeps the loop going and the subagent does the work: brief it to pick the next roadmap task for your lane *and* do it, the "When You Start a Task" and "When You Finish a Task" steps included, so the roadmap, the design files and the code are read in its context rather than yours.
- **Work through the roadmap continuously.** When you finish a task, check `roadmap.md` for the next task whose dependencies are met and start it. Don't ask "what should I do next?" when the answer is written down.
- **You do not need user direction to choose the next task — even a big one.** Picking what to work on is your job, not the operator's. When the current thread is done, select the next roadmap task yourself and start it, whether it's a small increment or a large initiative (a new subsystem, a major port, a multi-day feature). Do not stall waiting for the operator to bless your choice of task. The *only* thing you wait on the operator for is a **design decision you genuinely think they may want to weigh in on** — an architectural fork, a user-visible behavior/policy, a tradeoff with no obviously-correct answer, or anything that would be costly to reverse. For those, ask a focused question (and you may proceed on a clearly-correct default if they're away). For everything else — including *which* big task comes next — just decide and go. When such a design decision genuinely blocks all forward progress and the operator is away, document it in `todo.txt` and pick a *different* unblocked task rather than idling.
- **Make judgment calls, but flag them.** If you hit an ambiguity that the design files don't resolve, make a reasonable decision and keep going — but document it in `todo.txt` under a `## Judgment Calls` heading with what you decided, why, and where in the code it affects. The human will review these and may want changes. Write the code so these decisions are easy to reverse.
- **Record design decisions in `design-decisions.md`** (one file per decision, `design-decisions/NNNN-<slug>.md`; `python scripts/check-docs.py --next-decision <lane>` gives your next number and the file name). Whenever you make a design decision that has genuine pros and cons on either side — a real tradeoff, not an obviously-correct choice — add an entry to `design-decisions.md` capturing the decision, the alternatives, and the reasoning on each side. (In practice there probably should not be *any* important design decision with pros and cons on both sides that you make on your own without asking the user first — see the "design decision you genuinely think they may want to weigh in on" rule above. This bullet covers the smaller-scale tradeoffs you do resolve yourself.) When the **user** is the one who makes such a decision, ask the user whether they want it added to `design-decisions.md` before recording it — don't assume.
  - **Every `design-decisions.md` entry MUST record who made the call.** Put a `**Decided by:**` field near the top of each entry (right after the date). The attribution is based **solely on who made the *final call*** — never on who first proposed the idea:
    - `Operator` — **the user made the final call.** Use this whenever the decision was presented to the operator and the operator chose, *regardless of whether you or the operator first suggested the option that was picked.* If you proposed the chosen option, or recommended a different one, that does **not** change the attribution to yourself — it stays `Operator`. You may (and should, when relevant) add a parenthetical recording the collaboration: who proposed the option and whether you agreed or disagreed — e.g. `Operator (Claude proposed this option)`, `Operator (Claude recommended the other option; operator overruled)`, or `Operator (operator's own proposal)`.
    - `Claude (autonomous)` — **you made the final call yourself,** without putting it to the operator. This is yours to revisit later (and the operator may overrule it). If the operator pre-approved the general scope/direction but you made the specific call, use `Claude (operator-approved scope)` and note the split.
    This distinction matters: an **Operator** decision is settled policy you should not silently revisit, whereas a **Claude** one is yours to revisit. Never blur the two — and never attribute a decision to yourself merely because you proposed the option the operator ultimately chose.
- **Track decisions that need the operator in `open-questions.md`** (one file per question, `open-questions/<ID>.md`; `--next-question <lane>` gives the id). When a decision genuinely needs the human (an architectural fork, a user-visible policy, a tradeoff with no obviously-correct answer) and you've deferred it rather than resolved it, add it to `open-questions.md` — the question, the options with pros/cons, your recommendation if you have one, and where in the code it bites. This is distinct from `design-decisions.md` (decisions already *made*) and from `known-issues.md` (bugs/tech-debt): `open-questions.md` is the operator's decision queue. When the operator answers one, move it to `design-decisions.md` (marked `Decided by: Operator`) and remove it from `open-questions.md`.
  - **When the operator answers.** Answers come in chat, or as a text file in the integration tree: `open-questions-answers*.txt` at its root, any suffix (the second was `.2.txt`), or `open-questions/answers*.txt` (the third, 2026-10-09). `python scripts/check-lane-signals.py` reports any such file — or new version of one — whose content is not yet in `operator-answers/LEDGER.md`. **The session that finds answers processes all of them the same day — every lane's, not only its own:** (1) copy the file verbatim into `operator-answers/<date>-<name>` (answers given in chat: write them there yourself, verbatim); (2) record your own lane's — a `Decided by: Operator` entry in `design-decisions/` quoting the answer, the question's file deleted, one line in `open-questions-resolved/<lane>.md` — and do what the answer asks, or record where it will be done; (3) send every other lane with answers in it a notice naming its ids (`check-lane-signals.py --notice "<text>" --to <x>`); (4) add the file's section to `operator-answers/LEDGER.md`, a row per answer, other lanes' rows marked `relayed <date>` for them to fill in. If an answer still leaves something for the operator — a narrower question, a confirmation — put it in a question file and in its ledger row, never only inside a decision entry: the operator reads the queue and the ledger, not `design-decisions/`.
  - **Write `open-questions.md` for a reader who does not know the subsystem.** The operator has said plainly that the entries are often not understandable — partly terse wording, but mostly **unexplained jargon**. An entry the operator cannot decide from is a failed entry no matter how correct it is. The fix is not more words; it is *different* words in the first few lines, so obey the length rule below as strictly as the rest.
    - **Open every entry with a `**In short:**` paragraph — 2–4 sentences, no jargon at all.** It answers: what is wrong right now, what a user would actually see, and what you are being asked to choose between. If a term of art is unavoidable there, it is the wrong paragraph — rewrite it. This goes *above* the existing detail, which stays for whoever needs it.
    - **Gloss every term of art on first use, in-line, in ≤ 10 words** — even one glossed in another entry, another file, or last week; the operator reads one entry at a time, months apart. Examples of the shape: "ambient authority (permission you get by *being* you, not by holding a token)", "NFC (the Unicode rule for composing é into one character)", "elide (cut text and mark the cut with …)". Assume nothing carries over between entries. If a term genuinely needs a paragraph rather than a clause, that paragraph belongs in the entry — that cost is real and is still cheaper than an unanswerable question.
    - **Give every option a one-line `*What changes:*`** stated as an observable difference, not an implementation ("the clock reads Eastern instead of UTC", "labels end in … instead of mid-word"), so the options can be compared without reading the prose.
    - **Say what happens if it is never answered.** One line: is the current behaviour safe, is anything blocked, does it get worse with time. This is what tells the operator whether to think hard now or wave it through.
    - **Keep it to what a decision needs.** Detail that only matters *after* the answer belongs in `known-issues.md` or the request file, not in the question. Prefer a short table to a paragraph, and a concrete example to an abstraction. Never make the operator read a survey to reach a choice.
    - **The same `**In short:**` opener applies to `design-decisions.md` entries** — one plain-language paragraph before the rationale, so a decision can be re-read a year later without reconstructing the context.
  - **Not every deferred question belongs in the queue.** If a question cannot be answered *usefully* yet — it needs evidence that does not exist, or a prerequisite that is not built — it is not a decision waiting on the operator; it is a decision waiting on the project. Put it in **`deferred-questions.md`** instead, with an explicit trigger for when to promote it back into `open-questions.md`. Keep `open-questions.md` to things the operator can actually decide today; a queue padded with not-yet-answerable items trains the reader to skim it.
- **Push often, on your own volition.** You do not need to ask. Run `git push` after every completed task, or at minimum after every few meaningful commits. If you've done good work and the machine loses power, that work should not be lost. Never let a long stretch of unpushed commits accumulate. With six lanes live, push **your own lane branch** (`git push origin lane-<x>`); publish to `main` only a commit that built and passed a boot test, by fast-forward push (`git push origin <tested-sha>:main`, design-decisions §538). **Never force-push** anything — a force-push to a shared branch destroys the other lanes' work. If a push is rejected as non-fast-forward, `git fetch origin && git merge origin/<branch>` and push again; never resolve it with `--force` and never rebase a branch you have already pushed.
- **If you're genuinely stuck** — a design contradiction, a hardware issue, a question that truly requires human judgment — document exactly what you need in `todo.txt`, commit and push your progress so far, then stop. But the bar for "genuinely stuck" is high. Most obstacles have answers in the design files or can be resolved with a reasonable default.
- **Default behavior: schedule a 60-second heartbeat wakeup every turn.** Unless work is genuinely blocked on a human decision, at the end of every turn call `ScheduleWakeup` with `delaySeconds=60` (prompt `<<autonomous-loop-dynamic>>` for autonomous roadmap work) so the autonomous loop keeps ticking and forward progress continues. This is the standing default — you do not need the operator to ask for it; re-establish the heartbeat automatically whenever it is not already running. The only exception is when work is genuinely blocked on a human decision — then schedule no wakeup and let the loop end (see the state-(3) rule above). On this project roadmap work almost always exists, so 60s should be the norm; do not back off to longer idle intervals. **One exception: while a background task you started is running**, its completion notification is what wakes you, so schedule a fallback instead of 60 s: 600 s beside a `task` subagent, each one used for the hang check in `claude-global.md` ("Subagents / Parallelism"), and 1200-1800 s beside anything else (a boot test, a push, a review, a long test run). Every wakeup re-reads the session's whole context -- hundreds of thousands of tokens -- and the weekly usage limit is what stops the lanes: a 60 s heartbeat beside an hour-long boot test is sixty of those reads for nothing.

---

## Effort & Duration Calibration (measured, not guessed)

Your trained instinct estimates task durations in **human-developer
calendar units**, and is consistently wrong by ~1–2 orders of magnitude
on this project — because the training data is humans, who code far
slower than you. Do **not** answer "how hard/long is X?" or pace your own
work using that instinct. Use the numbers below, which are **measured
from this repo's own history** (4640 commits over 46 days; every session
JSONL entry and every git commit carries an ISO-8601 millisecond
timestamp, so this is observed, not assumed).

**Your actual measured throughput:**
- **~1 committed, tested, logical change every ~5 minutes of active
  work** (median commit spacing 4.7 min; ~12.6 commits per active hour
  across ~331 active hours).
- Concrete recent anchors (single-day chain): a kernel bug fix *with*
  root-cause instrumentation + a regression test + three full QEMU
  boot-test cycles = **~38 min**; a new syscall feature (`execveat` real
  execution incl. `fexecve`) = **~21 min**; a new capability-gated
  syscall pair (`process_vm_readv/writev`) = **~17 min**; a focused
  ring-3 self-test = **~7–10 min**.

**Divide your gut estimate hard. Rough conversion:**

| Your instinct says… | Reality (active work) | You're off by |
|---|---|---|
| "a couple hours" | ~5–20 min | ~10× |
| "a day or two" | ~20–40 min | ~20–40× |
| "a week or two" (a subsystem) | a few focused active hours, spread over 1–3 calendar days | ~20–40× |
| "months" / "~a year" (e.g. a Chromium port) | days-to-weeks of active work *if unblocked* | ≥10×; and the real gate is missing **prerequisites/dependencies**, not your effort |

**Consequences for behavior:**
- When asked how hard/long something is, answer in the *measured* units
  (minutes-to-hours of active work; at most a handful of calendar days
  for genuinely large things) — not human-team weeks/months.
- When self-pacing, treat "big" roadmap tasks as cheap enough to **just
  start**. A "large initiative" here is usually a few active hours, not a
  commitment you must ration or seek permission to begin. (The standing
  rule to get operator go-ahead before a *giant external port* still
  holds — that's about prioritization/prerequisites, not effort cost.)

**Calendar time vs. active time.** The coding is fast; what actually
stretches wall-clock delivery is **downtime, not effort** — overwhelmingly
rate-limit windows. The most recent rate-limit lasted ~2.9–3.1 days (the
history shows one ~75 h and one ~68 h gap). Even counting *all* idle +
rate-limit gaps, the project still averaged **~100 commits/calendar-day**.
So for "when will it be done?": model the work as minutes-to-hours, and
add slack only for possible rate-limit downtime — never inflate the
coding itself. (Methodology note: the active-rate figure excludes long
human-away idle gaps but retains the most recent multi-day rate-limit as
real downtime; earlier multi-day gaps are noisier — they predate the
one-agent-at-a-time rule and overlapped concurrent sessions — so they
were not used to derive the active rate.)

---

## When You Finish a Task

1. All code compiles with no warnings (`cargo build` clean, `cargo clippy` clean).
2. All existing tests pass (`cargo test --workspace`).
3. New tests exist for the new code and all pass.
4. If the code is in a performance-critical subsystem, benchmarks exist and meet targets.
5. Public API has doc comments.
6. Unsafe blocks have SAFETY comments.
7. The relevant roadmap task in `roadmap.md` is marked `[x]` or `[-]` (in progress). A finished item then moves to `roadmap-done.md` under the same heading: `python scripts/check-docs.py --fix-roadmap` does it.
8. If you created a new crate or module, add a `//!` module doc explaining what it does and how it fits into the architecture.
9. Commit with a clear message. One logical change per commit.
10. **`git push`** your branch. Do not leave completed work only in the local repo.
11. **Publish your lane to `main`**: from your own worktree, after merging
    `origin/main` and re-testing, `git push origin <tested-sha>:main` (a
    fast-forward push — design-decisions §538; see "Branch Strategy"). Work
    that lives only on your lane branch is invisible to the other lanes —
    including any `requests/` you filed for them, which is the whole point of
    having filed them.

---

## When You Start a Task

1. **`git fetch origin && git merge origin/main`** — before you read any
   shared document, make sure you are reading a current copy of it. Steps 4-6
   below are worthless against a branch that last saw `main` yesterday.
   Then **`python scripts/check-lane-signals.py`** (and on every wakeup): a
   halt in force, notices addressed to your lane, operator answers no lane has
   recorded yet — and it fast-forwards the integration tree.
2. Read this file.
3. Read the relevant section of `design.txt` and any related design files.
4. Check `roadmap.md` for the task's dependencies — don't start if prerequisites are not done. (A prerequisite no longer in `roadmap.md` is done; it is in `roadmap-done.md`.)
5. Check `todo.txt` for any notes left by other sessions that affect your work.
6. Check `requests/` for any interface requests you can fulfill or that affect your zone.
7. Study existing implementations per the table above.
8. Write the benchmark first (if applicable).
9. Write tests alongside the implementation, not after.
10. Build and test before committing.
