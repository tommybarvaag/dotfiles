# reclaim-disk

Reclaims disk space from three things that grow without bound and are never
collected: Turbo's local build cache, abandoned agent worktrees, and the temp
directories killed Vitest runs leave behind.

Dry run by default. Nothing is deleted without `--apply`.

```bash
reclaim-disk                      # report only
reclaim-disk --apply              # act on the report, after confirming
reclaim-disk --apply --yes        # skip the confirmation (required in scripts)
reclaim-disk --age 30 --apply     # keep the last 30 days of turbo cache
reclaim-disk --only turbo         # caches only
reclaim-disk --only vitest        # leaked Vitest temp directories only
reclaim-disk --temp-age 6         # leave Vitest temp dirs written to in the last 6 hours
reclaim-disk --source-root ~/_src --source-root ~/fuse   # scan these instead of the defaults
reclaim-disk --help
```

On a terminal the scan repaints a single status line as directories are found
and measured, and `--apply` asks for confirmation before deleting. Piped or in
CI it emits neither — output is the report alone, with no escape sequences —
and `--apply` without `--yes` refuses rather than deleting unattended.

Turbo caches are looked for under `~/src` and `~/.t3` by default; `~/.t3` is
where T3 Code keeps its agent worktrees, each with a `.turbo/cache` of its own.
`--source-root` is repeatable and replaces the defaults when given. Every root
is resolved to its physical path before it is walked, and two spellings of one
root are walked once. Roots may nest, and a cache reached from more than one is
planned once. A cache inside a worktree the same run removes is left to that
removal rather than planned twice — and because both are named by their
physical paths, that holds even when a source root reaches the worktree root
through a symlink.

Vitest temp directories are looked for in every place `os.tmpdir()` can have
pointed for the runs that leaked them: `$TMPDIR`, the per-user `/var/folders/…/T`
that `getconf DARWIN_USER_TEMP_DIR` names whatever `$TMPDIR` says, and
`/private/tmp`, which agent harnesses often hand their children. They are handed
to the same walk as any `--temp-root`, which resolves each to its physical path,
so `/tmp` and `/private/tmp` are searched once; a default that does not exist is
skipped, and one that exists and cannot be read fails the scan like any other
root.
`--temp-root` is repeatable and replaces the defaults when given. The report
folds them into one row per root, because a busy machine leaks thousands a day.

## Why it is shaped this way

Turbo never evicts its local cache. A monorepo built daily for a year will
carry hundreds of gigabytes of `.tar.zst` artifacts, each one reproducible by
rebuilding. Agent worktrees are worse: each is a full checkout with its own
`node_modules`, abandoned the moment its subagent exits.

Both are safe to delete _in general_ and dangerous to delete _blindly_, because
an abandoned worktree occasionally holds the only copy of something. The tool
is built around that distinction.

Vitest is the third. Every project of every run gets `<tmpdir>/<nanoid>/`, each
transformed module is written into `<environment>/<sha1 of its id>` beneath it,
and the directory is removed only when the run closes cleanly. A run that is
killed instead — an agent's timeout, a Ctrl+C, a crashed worker — leaves it
behind, at 50–220 MB a time. With dozens of agents running tests that came to
over 400 GB in a few days, all of it in a temp directory nothing ever empties.

## Leaked Vitest temp directories

The temp root is shared by everything on the machine, and the name proves
nothing: `cursor-agent-logs-501` and `toast-review-ha6vdvqk` are 21 nanoid
characters too, and the second is a whole repository checkout. So a directory
is taken only on positive evidence about everything it holds
(`vitest.blood`): it holds only directories, each of those holds only
regular files named by a SHA-1, and there is at least one. A single README,
symlink, nested directory or differently-named file means something other than
Vitest put it there, and the directory is not even reported — it was never a
candidate. A file directly inside it settles that before any of its
subdirectories is read, so a 21-character checkout holding an unreadable
directory beside its `package.json` is dropped, not reported as unreadable.
The subdirectories are then read one at a time, and the first that rules the
directory out settles it the same way: one that cannot be read is reported only
when nothing else it holds disqualified it.

A recognised directory is deleted only when nothing has been written into it
for `--temp-age` hours (default 1). A run that is still going keeps writing
modules into it and reads them back by path, so deleting it would fail the run.
Staleness is taken from the environment directories as well as the project
directory, because a new module moves the mtime of `ssr/` and leaves its parent
alone. One written to recently is reported under "Left alone".

Immediately before each deletion the directory is read again, `lstat` first and
the listing only after it. If anything was written into it since the survey it
is refused, because that is a run still in progress. If it is no longer a
directory Vitest could have left — a regular file, a symlink, a dangling one, or
an environment directory turned into a link — it is refused too, and left
exactly as it is. Only `lstat` finding nothing at the path means it is gone: its
run finished and cleaned up after itself, which counts as done, not as a
refusal, and nothing is removed — whatever appears at that path afterwards is
not what the survey found.

The trade-off: nothing in the directory says whether its run is alive, and mtime
cannot see a watch-mode session that has sat idle past the cutoff. That session
loses its directory and its next re-run fails. Nothing is lost — every file in
it is a regenerated transform — but raise `--temp-age` while one is open.

## Safety

A worktree is classified from `git status --porcelain -z --ignored=matching`
into one of four states, and the action follows from the state:

| State          | Meaning                        | Action                                             |
| -------------- | ------------------------------ | -------------------------------------------------- |
| `Clean`        | Git recorded everything in it  | Delete                                             |
| `IgnoredOnly`  | Holds only ignored paths       | Archive the irreplaceable ones, then delete        |
| `Untracked`    | Holds files git never recorded | Archive to `~/.reclaim-disk-archives`, then delete |
| `TrackedDirty` | Holds edits to committed files | **Keep** — reported, never touched                 |

The archive is read back and every planned path accounted for before the
worktree is removed, so a failed `tar` leaves the worktree intact rather than
destroying the only copy. Contents, not size: a clean exit code does not mean
`tar` archived anything, and a byte count cannot tell a partial archive from a
complete one — a gzipped empty tar is 29 bytes, not zero.

`tar` lists some names in another spelling than git does. It may write `å` as
two characters, so a non-ASCII name that is missing under its own spelling is
accepted when an otherwise unexplained name in the archive is the same file on
disk, by device and inode. It also escapes a newline or a backslash, and a
worktree holding a file with one of those in its name is refused and kept.

The file list reaches `tar` on stdin, NUL-delimited, rather than in argv. `tar`
reads an argv operand beginning with `@` as _read entries from this archive and
add them to the output_, and `--` does not turn that off; it stops option
parsing only. An untracked file called `@backup.tar` was therefore never
archived, and when the name beside it happened to be a readable archive, `tar`
exited 0 having quietly skipped it — a non-empty archive, a passing size check,
and a worktree deleted with the only copy of that file inside it. Feeding the
names on stdin removes the interpretation entirely, and removes the argv-length
ceiling on how many untracked files a worktree may hold. Both halves are tested
against a real `tar` and a real worktree — see [Tests](#tests).

### Ignored paths are the fourth state, not the absence of one

`git status --porcelain` does not list ignored files. Without `--ignored` a
worktree holding nothing but a gitignored `.env` produces no records at all,
classifies as `Clean`, and is deleted with no archive and no mention in the
report — which is precisely the loss this tool exists to prevent, on precisely
the files agents write: `.env`, `.env.local`, `.claude/settings.local.json`,
local dev databases. The union was total over what it was shown; it was the
_input_ that dropped a whole category before the classifier ever ran.

So the status is read with `--ignored=matching`, and ignored paths are carried
into the state. They cannot be archived wholesale — a worktree's
`node_modules` is gigabytes of it — so the split is by name, in `plan.blood`,
where every other policy lives: a path with a segment in `REGENERABLE`
(`node_modules`, `dist`, `build`, `target`, `.next`, `.turbo`) is something a
rebuild puts back and is dropped; everything else joins the untracked files in
the archive. A worktree whose only content is regenerable is still deleted
outright, and one holding an ignored `.env` is not.

### A refusal is about one entry, not the run

Everything `apply` can be stopped by is a fact about a single entry: the
worktree was written into since the survey, `tar` could not write the archive,
`rm` was denied. None of them says anything about the entries behind it — all
of which were confirmed in the same breath — so none of them ends the run. Each
becomes a line naming the path and the reason, the rest of the plan is carried
out, and the run comes back with an `Outcome` either way. The process still
exits non-zero when anything was refused.

One of those three is not like the others, and the report says so. `rm -r`
unlinks depth-first, so a removal denied partway through — a cache whose
`.turbo` parent is read-only, say — leaves everything it had already unlinked
gone. Calling that `refused:` would tell the user the target is intact when it
is not, so the outcome carries what survived (`Untouched` or
`PartiallyRemoved`) alongside the reason, and the line reads `partially
removed:` instead. Every impediment states which it is, case by case, so a new
one cannot inherit the reassuring wording by default.

That matters most for the archives. Archiving moves the only copy of a
worktree's files into a tarball and then deletes the worktree, so the archive's
path — printed from the outcome — is the user's only pointer to them.
A run that abandoned the outcome to propagate one entry's failure would destroy
files and then throw away the receipt.

The status is read with `-z`. Without it git applies C-style quoting to any
path holding a space, a quote, a backslash or a non-ASCII byte, so `notes æ.md`
arrives as `"notes \303\246.md"` — a name `tar` cannot stat. `-z` turns quoting
off and terminates each record with a NUL, so the bytes git printed are the
bytes the archive is built from.

### A worktree is parsed, not assumed

The worktree scan finds candidates by position — two levels under the worktree
root — and position is a bound on the search, not evidence about anything. A
standalone clone, a main checkout, or a stray directory inside whatever
repository the worktree root happens to sit in all answer `git status` and
`git rev-parse` perfectly well, because `git -C` searches upward; a clone even
answers "clean", while holding the only copy of its own object database.

So being a linked worktree of a named repository is established rather than
assumed, by one `git rev-parse --path-format=absolute --git-dir
--git-common-dir --show-toplevel`: the work tree's root must be the candidate
itself (not some ancestor's), and the candidate's own git directory must differ
from the shared one (a linked worktree keeps its own under the repository's).
Anything else is reported under _Left alone_ as `not a linked worktree`. That
one check is also what keeps `git worktree prune` from being aimed at a
repository the user never pointed the tool at.

The state is re-read immediately before the irreversible delete, and the
worktree is left alone if it no longer matches what the plan was built from.
The survey reads `git status` before the confirmation prompt, and the prompt
waits as long as you do — while the agent this worktree belongs to may still be
writing into it. The re-check can only refuse an entry; it never adds one, never
re-decides anything, and never stops the entries behind it.

After deleting worktrees, `git worktree prune` runs so the parent does not
accumulate registrations pointing at directories that no longer exist. The
repositories are derived from the worktrees being removed — a worktree names
its own repository, via `git rev-parse --git-common-dir` — so the set is exactly
the repositories losing a registration, and the report lists them by name
before you are asked to confirm. A repository that owns nothing in the plan is
never touched, and one whose worktree was refused is not pruned: the same
function derives the reported set from the planned entries and the pruned set
from the entries that actually went, so the second is a subset of the first by
construction.

## The plan is authoritative

`apply` takes the plan that was printed and nothing else, and acts on what each
removal in it says. That matters most for `--age`. The day count is resolved
into a cutoff _instant_ once, at the command line, and that one instant selects
the entries to measure, is what the report prints, and selects the entries to
delete. A run left at the confirmation prompt across midnight still deletes by
the instant it showed. The entries themselves are judged again as each is
reached, so one a build used since the survey is kept.

A cache entry counts as stale by its own mtime, compared in whole seconds, as
`find -not -newermt` would. A stale directory goes whole.

`--age` must be a whole number of days from 1 to 3650, and `--temp-age` a whole
number of hours from 1 to 87600. Only an age within bounds makes a `Cutoff`, so
an age of zero cannot become an instant that everything on disk predates.

## Structure

A pure core, one application service that orders the effects, and the code that
touches the machine behind two narrow services. Everything is in `src/`:

```
pure
  kilobytes.blood      sizes: rounding, totals, printing
  cutoff.blood         --age and --temp-age, resolved to an instant
  worktree.blood       what `git status` says a worktree holds
  vitest.blood         what a directory must hold to be one Vitest leaked
  plan.blood           every decision: removed, archived, kept, pruned
  report.blood         the report and the outcome as text
application
  disk.blood           Inventory (reads) and Mutator (writes), and their failures
  reclaim.blood        survey and apply
machine
  inventory.blood      the live Inventory: sizes, git, df, getconf
  search.blood         the directory walk behind every search
  vitest_reader.blood  the lstat-first read of a Vitest candidate
  cache_entries.blood  which entries of a cache --age selects
  mutator.blood        the live Mutator: tar, removal, git worktree prune
  subprocess.blood     running a command
  os_error.blood       operating system errors as text
  progress.blood       the status line
command line
  cli.blood            flags, the run and its exit code
  confirm.blood        the prompt
  main.blood           the composition root
```

The split between the two services is load-bearing. A function can only use a
service it declares, and only `main` and tests supply these two. `survey`
declares `needs { Inventory, Tasks }`, so a survey that called `Mutator` would
not compile. `apply` declares `Mutator`, and so do its helper `carry_out` and
`run`, the command line's function that calls both halves.

The compiler does not prove that `Inventory` only reads. The live one holds
`std.os.Libc`, which it needs to read the disk and which could also delete. That
it deletes nothing rests on review, and on the test that a survey changes
nothing.

Sizes come from [`bdu`](https://github.com/anomalyco/blood/tree/v0.0.19/apps/bdu),
used as a library, and are what `du -sk` prints: disk blocks, a hard-linked file
once per measured directory. `git` and `tar` stay subprocesses, because deleting
a worktree safely depends on exactly what they do. They get an argument list and
never a shell.

The walk skips `node_modules` and `.git`, does not follow symlinks and does not
look below a match. Roots are resolved to physical paths and de-duplicated before
anything is walked, so every path in the report is physical.

## A failure is never an empty result

A command that fails yields a reason and no output, and so does one whose output
was cut short. A directory with anything in it that could not be read has no
size: it is reported under _Left alone_ with the reason, and has no size to add
to the total. The same goes for a directory below a search root that is gone or
denied when the search lists it, so a cache hidden behind one is not missed in
silence. None of these ends the run.

What does end it is a search root that exists and cannot be read, any other error
while listing a directory below one (`EMFILE`, too many open files, or `EIO`, a
failing disk), or free space that cannot be read before the first deletion. After
such a listing error nothing about the scan can be trusted. Each prints one line on
**standard error** and exits 1, so a pipe still holds the report alone:

```
error: could not scan /Users/me/src looking for build caches: EACCES: permission denied, scandir '/Users/me/src'
```

A root that does not exist holds nothing. The roots have defaults, and a machine
that never ran the agent tooling has no `~/.grok/worktrees`.

| Exit code | When                                                                              |
| --------- | --------------------------------------------------------------------------------- |
| 0         | The report was printed, the plan was carried out in full, or the user declined    |
| 1         | The scan failed, something was refused, or `--apply` had nobody to ask            |
| 2         | The command line did not parse. Nothing was read                                  |

At the prompt only `y` confirms. `n`, Enter, Ctrl-C and the end of input
decline. Any other key, a paste or an arrow key included, rings the bell.

## What changed from the TypeScript version

The tool was first written in TypeScript with Effect. Reports, outcomes and
deletions are the same. What differs:

- The command line is stricter. A repeated `--age`, `--only`, `--worktree-root`
  or `--temp-age` is refused instead of the first one winning, and a command line
  that does not parse exits 2 instead of 1. `--wizard` and `--log-level` came
  with the old framework and are gone.
- At the prompt, `t` no longer confirms and `f` no longer declines. A pattern
  mistake in the old prompt library made them answers.
- `HOME` must be set.
- The text after an error code is the operating system's, so a few errors read
  differently: `ELOOP` says `too many levels of symbolic links`, not `too many
  symbolic links encountered`.
- A cache whose path holds a newline is measured and removed. It used to be
  reported as unmeasurable.
- Git output that is not valid UTF-8, or is too long to read whole, makes the
  worktree unexamined instead of being guessed at.

## Development

The tool is written in [Blood](https://github.com/anomalyco/blood) and compiled
to one native binary. `brew bundle` installs the compiler. `package.blood` pins
its version, and a newer `blood` fetches and runs the pinned one.

```bash
cd ~/.dotfiles/tools/reclaim-disk
blood pkg fetch    # once, and after package.blood changes
blood check src
blood lint src
blood test
blood build --release -o /tmp/reclaim-disk
```

CI runs the same commands on macOS for every pull request and push to `main` that
touches this package. `check` and `lint` name `src` because the `bdu` dependency
has an entry point of its own that they reject. There is no format check:
`blood fmt` is not implemented in 0.0.19. `lint` gives one piece of advice and
passes: the discarded write failure in `progress.blood` is deliberate, because
progress that cannot be shown must not fail a scan.

`blood test` skips code that no test reaches, so it does not replace `check`.

`install.sh` builds the release binary beside `~/.local/bin/reclaim-disk` and
renames it into place. It must not build straight to that path: on a machine set
up before the tool was compiled, that path is a symlink into this repository.
After changing the tool, run `install.sh` again to update the installed command.

## Tests

The tests sit beside the code as `src/*_tests.blood`. The pure core is covered by
tables. Everything else runs on a throwaway tree (`temp_tree_tests.blood`) with
real repositories, real worktrees, real `git` and real `tar`. Nothing stands in
for the disk, because a substitute cannot fail the way a filesystem does. Three
things around it are faked: a terminal's raw mode (`FakeTerminal`), the standard
streams (`Stdio.Capture`), and in one test the time (`Clock.Fixed`). Tests assert
what survived on disk.

- `survey_tests.blood`: what is found, what is measured and against what `du`
  says, what is recognised, and that a survey changes nothing.
- `apply_tests.blood`: what is removed, archived, refused and left half-removed,
  including everything that can change between the survey and the deletion.
- `cli_tests.blood`: arguments, both output streams, the prompt and exit codes.

Two seams make that possible. The directory archives go to is an argument of the
live mutator, and archives are named from the `Clock` service, so a test that
stops the clock knows which file a run is about to write.
