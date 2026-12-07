# ze.sh: Changelog

## v4.1.5 (2026-12-07)
* **hardening against non-default IFS**: `ze -o`/`ze -p` no longer fail when
the user's shell has a non-default `IFS` (e.g. `IFS=$'\n'`). The respective
command (`_ZE_OPEN`, `_ZE_PAGER`, `VISUAL`, `EDITOR`, `PAGER`) is split into words
using a function-local default `IFS`, so a value such as `less -NRS` is never
treated as a single command name. Furthermore, quote `$fdex` in `_ze_dig` and
`$?` in `_ze_init` so that even very unusual choices like `IFS=f` cannot affect
them.

## v4.1.4 (2026-11-19)
* **Search**: fix handling of `-` as an additional search term (e.g. `ze foo -`).

* **Command configuration**: remove `_ZE_CMD` and define a `ze` function only if
that command name is not already in use.

* **README**: clarify the three configurations: explicit `ze`, tracking ordinary
`cd`, or routing all navigation through `ze`.

* **tcsh wrapper**: improve file opening/paging and directory-change recording.

* **Database**: reject relative pathnames passed to the recorder.

## v4.1.3 (2026-11-07)
* **fish and tcsh wrappers**: an `OLDPWD` inherited from the parent shell no
longer takes precedence over the wrapper's own record of the previous directory.

* **dash wrapper**: `ze -` now follows the shell's own previous directory
(`OLDPWD`) like `cd -`, including plain `cd` commands issued in between. The
wrapper no longer exports `_ZE_OLDPWD`.

## v4.1.2 (2026-11-01)
* **backend driver and shell wrappers**: add `-N` no-action mode to `ze.sh` (print
the target `ze` would act on; enforce literal-path priority over pattern
matching). `zex.sh` dispatches non-trivial invocations to `_ze -N`. Fish/dash
classify `-N` as report. Fixes wrapper/native divergence for unrecorded literal
directories with `-c`/`-b`/`-r`/`-t` or multi-word names.

* **dash and fish wrappers**: move `--` from inside `_ze_cd` to its call site.
Restores `cd -P link` via `alias cd=_ze_cd` in dash (v4.1.1 regression). Fish
gets the same change for parity (although no behaviour change).

## v4.1.1 (2026-10-31)
* **fish and dash wrappers**: honour `_ZE_RESOLVE_SYMLINKS` when recording paths
and consistently bypass `CDPATH` during directory changes.

* **fish wrapper**: fix `ze my-service` printing the path instead of changing into
the directory (an argument with an `e` in the word after a hyphen, e.g.
`dot-files`, was taken for `-e`). Fix `-o` and `-p` not being recognized after
another option letter in a bundle (e.g. `-bo`).

* **backend driver and shell wrappers**: support `--` as an option terminator,
allowing directory names beginning with `-` (e.g. `ze -- -foo`) to be used as
literal paths. Also treat a bare `ze --` like `ze`, resolving to `$HOME`.

* **background recording**: diagnostics from `_ze_record` (e.g. failures caused
by an unwritable database directory) are no longer discarded. Job-control
notifications from legacy ksh93u+ (e.g. macOS `/bin/ksh`) remain suppressed.

## v4.1.0 (2026-10-25)
* **dash wrapper**: now supports the complete `ze` option set like the fish
wrapper (`-e`, `-h`, `-l`, `-V` and bare `-c` print instead of changing directory,
`-o`/`-p` open files, bundled options are recognized). `_ZE_xxx` variables must
be exported from the parent shell. **Incompatible change**: the aliases defined
by `ze.dash` (`cd=ze`, `zd`, `zf`, `zo`, `zp`, `zl`) are gone (you might add
`alias cd=ze` yourself).

* **tcsh wrapper**: the current directory is no longer recorded as a visit after
failed or reporting calls. **Incompatible change**: aliases renamed (`zl` ->
`ze-l`, `zo` -> `ze-o`, `zp` -> `ze-p`, `zol`/`zpl` -> `ze-lo`), `zd`, `zf`,
`zod`, `zof`, `zpd` and `zpf` removed (use `ze -d` and `ze -f`), `ze-e`, `ze-h`
and `ze-V` added.

* **minor behaviour change**: `ze -h` prints a usage line to stdout (was stderr).

* **corner case fix**: `ze -o`/`-p` no longer treat text files consisting only of
blank lines as binary. Files directly below `/` are recorded as `/name` (was
`//name`).

## v4.0.0 (2026-10-20)
* **breaking change**: `ze -l` and the `ze -f` listing now abbreviate pathnames
below `$HOME` as `~/...`. The database format, pattern matching, `-c`, scoring
and `ze -e` (which prints absolute pathnames) are unchanged. Scripts that parse
`ze -l` for absolute pathnames need to use `ze -e` instead or expand a leading
`~/` themselves. The abbreviation is not applied if `$HOME` is a symlink and
`_ZE_RESOLVE_SYMLINKS` is set.

* **new option** `-b`: basename matching. The end of the match must lie within
the final path component, i.e. the last pattern term matches inside the basename
(analogous to zoxide's last-component rule, applied to regular expressions): `ze
-b foo` is equivalent to `ze '(foo)[^/]*$'`. Has no effect on patterns ending in
`$`.

## v3.5.0 (2026-10-10)
* **behaviour change**: unknown options are now treated as error (exit status 2)
instead of being silently ignored.

## v3.4.2 (2026-10-08)
* **fish wrapper**: fix `-e` flag not recognized when embedded in compound flag
(e.g. `-fe`).

* **migration**: database conversion now also covers zoxide; converter script
generalized to accept both z.sh and zoxide output formats.

## v3.4.1 (2026-09-30)
* **fix fzf preview crashing under non-POSIX login shells (e.g. fish)**: the
  `--preview` command built by `ze -f`/`ze -d` used POSIX assignment syntax
  (`pathname={2..}; ...`), which fish's parser rejects. The path placeholder
  is now interpolated directly, and both `fzf` calls pin `SHELL=/bin/sh` so
  the preview always runs under a POSIX shell regardless of the user's login
  shell — this also stops the login shell's own aliases/functions (e.g. a
  fish `ls` wrapping `eza`) from leaking into the preview.

* **fix truncation of TAB-containing filenames in interactive selection**:
  the CLI selector and both fzf-based finders extracted the displayed
  path by field position (`$NF`, `cut -f2`), which silently truncated any
  path containing a literal tab. Extraction is now anchored to the known
  rank/index prefix instead, so embedded tabs survive intact.

* **warn instead of silently dropping `|`-containing pathnames**: the
  on-disk database still uses `|` as its field separator, so a path
  containing a literal `|` still can't be recorded. `cd`/`open` to such a
  path now prints a notice rather than failing silently and leaving no
  trace of why the path is unreachable by later pattern search.

* **harden database pruning against legacy corrupt entries**: the
  size-triggered pruning pass in `_ze_init` now discards any line that
  doesn't split into exactly 4 fields, matching the sanitation already
  applied on every `cd`/`open`. Closes a narrow gap where an already
  corrupt legacy entry could survive a prune instead of being purged.

* **interactive selector polish**: the CLI selector's prompt now names the
  current mode ("select dir/file [1-N]"), is colorized, and right-aligns
  the index column to the number of candidates shown.

* **docs**: manpage now states `zef.db`'s location explicitly and fixes a
  minor wording issue in the `-d`/fd section.

## v3.4.0 (2025-09-26)
* **interactive selection**: provide a basic CLI selector for interactive
selection when fzf is unavailable. Set `_ZE_NO_FZF` to non-empty value to force
the CLI selector even when fzf is installed.

* **remove bash/zsh tab completion**: this z.sh legacy seems not worth keeping
any longer in view of interactive selection capability.

## v3.3.6 (2026-09-25)
* **fish wrapper simplification**: the wrapper has been overhauled and drastically
simplified. It now cleanly delegates all actions not involving directory
navigation (i.e. reporting and file tracking mode) completely to zex.sh/ze.sh.
This required a modification of zex.sh which thus needs to be updated in the
user's setup, too. Moreover, a bug in the _ze_cd.fish helper preventing correct
'ze -' behaviour has been fixed.

* **add a test whether selected file is readable in file tracking mode**:
previously unreadable files where recorded/updated in the db, which is not
desirable.

## v3.3.5 (2026-09-20)
* **fix file opening and file selection via fzf under zsh**: zsh does not
word-split unquoted parameter expansions, so `-o`/`-p` failed with
`command not found` for multi-word editor or pager commands (including the default
`less -NRS`), and `-of`/`-pf` found no match unless combined with `-r` or `-t`.
The command string is now correctly word-split under zsh, too, and the chosen
options are passed as an array to the constructed `fzf` call.

* **fix `-c` (restrict matches to subdirectories of the current directory)**:
`-c` built a regular expression from `$PWD`. It included sibling directories
sharing a name prefix (`proj` matched `project2`), failed for paths containing
`[`, matched too loosely for paths containing spaces, made the query
case-sensitive if `$PWD` contained upper-case letters and, with
`_ZE_RESOLVE_SYMLINKS`, matched nothing below a symlinked directory. `-c` is now
an exact path prefix test. Side effect: `ze -c name` takes the direct jump if
`name` is a directory in `$PWD`.

* **ignore `CDPATH` internally**: direct jumps (`ze <dir>`) and the path
resolution used when opening files no longer consult `CDPATH`. Previously a
`CDPATH` match could win over a directory in `$PWD` (bash, ksh93, mksh) or make
opening a file given by a relative path fail. Directory names starting with `-`
(given after `--`) are now accepted.

* **don't drop non-UTF-8 file names in dig mode**: with `-d` in file mode the
filter for binary file extensions ran in the user's locale. With GNU grep,
names containing bytes invalid in that locale (e.g. latin-1 names under a UTF-8
locale) were silently dropped from the candidate list. The filter now runs
under `LC_ALL=C`.

* **report failing database pruning at startup**: a failure while pruning the
file database was ignored and a failure for the directory database prevented
ze from loading without any message. Either now aborts initialization with an
error message.

## v3.3.4 (2026-09-18)
* **fix a locale-dependent database corruption bug**: under a decimal-comma locale
(e.g. `de_DE.UTF-8`, `fr_FR.UTF-8`) using an awk implementation that honors
`LC_NUMERIC` for number formatting (gawk, macOS's bundled awk), the score field
was written with a comma decimal separator, while the `sort` calls used for db
pruning are using `LC_ALL=C` for performance reasons (and thus expect a decimal
point as a side effect). This silently truncated the sort key to its integer
part, corrupting pruning order. All score read/write/sort paths now force
decimal-point formatting regardless of the invoking shell's locale.
*Affected users*: only those who ran ze.sh under a decimal-comma locale before
this fix. If affected (if unsure, check format of last column in db), you need to
fix your database (global replacement of comma by point usually is sufficient
presuming absence of pathnames containing verbatim comma characters).

## v3.3.3 (2026-09-09)
* **provide paging in file tracking mode**: a new `-p` option is provided as
alternative to `-o` which opens the selected file in a pager (useful when the
intent is read-only inspection rather than editing).

* **new config variables `_ZE_OPEN` and `_ZE_PAGER`**: if set, these variables
define the command to use for opening the file selected with `-o` and `-p`,
respectively. This offers the possibility to choose defaults that differ from
global settings of `EDITOR` and `PAGER`.

* **add version information**: provided via a new `-V` option.

## v3.3.2 (2026-08-30)
* **`_ze_open`: honour `_ZE_RESOLVE_SYMLINKS`**: path resolution in file-open
  mode now follows the same symlink policy as directory-jump mode: logical
  paths are preserved by default, physical paths are used only when
  `_ZE_RESOLVE_SYMLINKS` is set.

* **remove `_ZE_EXCLUDE_DIRS` and `_ZE_EXCLUDE_FILES`**: these configuration
  variables served no defensible purpose in ze.sh. The EMS scoring model
  eliminates the score-jump problems that presumably motivated exclusion lists in
  z.sh, and the user controls what gets recorded through the choice of command
  (`ze` vs builtin `cd` for directories; `ze -o` vs `$EDITOR` for files).

## v3.3.1 (2026-08-28)
* **regression fix**: `ze -d` (dirs-mode dig) reported "no match" unconditionally.

* **regression fix**: bare `ze -c` failed to list when run from a directory
  whose path contains characters like `.`.

* **file safety**: binary-file detection no longer misclassifies some valid
  text files (e.g. shell rc files) as binary.

* **FS in pathname**: ze.sh uses `|` as its field separator, so pathnames
  containing a literal `|` corrupt db parsing. This release blocks new such
  entries and cleans up existing ones over time; if you have such a path in your
  history, expect a brief window before it's fully purged. A cleaner fix
  (pathname as last field, removing the delimiter conflict entirely) is deferred.

## v3.3.0 (2026-08-25)
* **file tracking**: added optional file tracking with a separate `zef.db`
database. The new `-o` option opens and records selected text files, with
`-f`/`-d` supporting ranked and filesystem-based file selection.

* **file safety**: added filtering of common binary file types during filesystem
search and checks to prevent non-text files from being opened in the editor.

* **zsh compatibility**: fixed use of `cd` under zsh without requiring
`set -o POSIX_BUILTINS`.

* **robustness**: generalized database initialization, pruning, filtering, and
commit handling to support both directory and file databases, including
additional safeguards against misuse of internal functions.

## v3.2.1 (2026-08-15)
* **`set -u` compatibility**: fixed sourcing and operation under shells using
`nounset`, including unset optional variables, positional arguments, and
exclusion-directory arrays.

* **documentation**: clarified command-line options, updated the default database
size to 640 entries, and documented the shell functions defined by `ze.sh`.

## v3.2.0 (2026-07-15)
* **directory discovery (`-d`)**: added an explicit filesystem discovery mode
using `fd` and `fzf`. The selected directory is immediately added to the ze
database, making it available for subsequent pattern-based jumps.

## v3.1.5 (2026-07-10)
* **dash support**: alias definitions and a `ze()` function provided in
`contrib/dash/ze.dash`. POSIX-compatible except for a single use of `local`
(a `dash` extension), which may be removed for strict compliance.

## v3.1.4 (2026-07-09)
* **backend driver**: `zex.sh` now does pathname resolution first in case the
wrapper does not (or cannot) do this anyway. This especially enables tcsh
support. It remains preferable, however, to let the wrapper handle this where
possible, in which case this new code is not triggered.

* **fzf interface**: the fzf window now provides a terse 'ls' preview.

* **tcsh support**: alias definitions provided in `contrib/tcsh/ze.csh`.

## v3.1.3 (2026-07-04)
* **fish wrapper**: major simplification and improvement of `ze.fish`.
`_ze_record` now accepts an optional second argument specifying the previous
working directory. This allows the wrapper to specify the correct `OLDPWD` value
explicitly. `zex.sh` and `_ze_cd.fish` adjusted accordingly. The wrapper now
delegates option handling to `ze.sh` as far as possible. There remains a single
corner case where `ze.fish` behaves different from native `ze.sh`: the call `ze -t
brandnewdir` where `brandnewdir` is not yet in the db will cd to that dir in
native use while in fish it will be a no-op (handled as failed db lookup). This
really only concerns calls with an additional option, `ze brandnewdir` will always
succeed.

* **fzf interface**: fix infinite recursion corner case (added missing
end-of-option indicator). `_ze_fzf` now prints the selection and delegates
execution of cd to caller.

* **option parser**: simplify parsing logic. Behavioural change: unrecognized
options are now silently stripped from options string prior to command execution.
A call like `ze -s` no longer treats `-s` as pattern but executes as bare `ze`
(which jumps to $HOME). To enforce pattern interpretation, use `ze -- -s`.

## v3.1.2 (2026-07-02)
* **fish wrapper**: `ze -` toggle implemented via `$_ZE_OLDPWD`, matching bash/ksh
semantics.

* **fish wrapper**: `cd -` toggle implemented in `_ze_cd.fish`, matching bash/ksh
semantics.

* **fish wrapper**: valid pathname argument now takes priority over db pattern
matching, in line with native behavior.

* **fish wrapper**: `ze -r`/`-t`/`-c` with no pattern now correctly go to `$HOME`,
matching native behavior.

* **fish wrapper**: fzf abort no longer reported as error.

* **fish wrapper**: `cd.fish` renamed to `_ze_cd.fish`.

* **function rename**: `_ze_add` renamed to `_ze_record` throughout.

* **backend driver**: `zex.sh` `--add` flag renamed to `--record`.

* **backend driver**: `zex.sh` now locates `ze.sh` relative to its own path: both
must reside in the same directory.

## v3.1.1 (2026-06-29)
* **fix oversight**: shellcheck workflow on github now picks up zex.sh as well and
we need to tell shellcheck to ignore the sourcing of ze.sh in that file since it
already has seen it.

## v3.1.0 (2026-06-29)
* **add fish shell support**: wrapper functions (`ze.fish`, `cd.fish`) and a
backend driver (`zex.sh`) have been added. The native implementation remains
unchanged. fish communicates with it through the backend driver. The README has
been updated with fish installation and usage instructions.

* **ze -f now honours -r or -t**: when `-r` or `-t` are specified in addition to
`-l` or `-f`, sort order is adjusted accordingly.

## v3.0.2 (2026-06-23)
* **refactor of _ze**: the previous monolithic _ze function has been split into
three helpers _ze_add, _ze_complete, _ze_query. _ze performs dispatch only.

* **pruning logic**: database rewrite during pruning now uses %.17g formatting
for score serialization, matching the precision used in update logic.

## v3.0.1 (2026-06-23)
* **store scores with full floating point precision**: previously scores were
stored with awk's default OFMT of %.6g. Over large numbers of recurring updates
rounding errors then accumulate, though with no relevant practical impact on
ranking. The db now uses %.17g, guaranteeing lossless IEEE 754 double round-trip
serialisation.

## v3.0.0 (2026-06-20)
* **switch from wall clock to event clock**: this is a fundamental change from
legacy behaviour that immediately resolves all issues with inactivity periods.
The previously used heuristic timeline normalisation is now redundant and has been
removed. The switch to event clock constitutes a breaking change regarding db
semantics (rather than format): column 3 previously held wall-clock timestamps and
now holds the global cumulative cd event count at time of last visit. The z -> ze
migration recipe in the README has been updated accordingly. No further changes
to db layout and semantics anticipated for the future.

* **_ZE_LAMBDA default**: this variable now is expressed in different units
(previously: 1/s, now: 1/cd-action) and the numerical default value now is 8e-3
(half life: 87 cd actions).

## v2.0.0 (2026-06-18)
* **changed default for symlink resolution**: the default now is to _not_ resolve
symlinks to physical paths, see README for further details.

* **remove -x option**: the use case for this option has always been narrow, and
removal of a single database entry is hardly ever desirable given ze.sh's
exponential scoring model, where old infrequently-visited entries naturally decay
to low scores and are eventually removed once the database exceeds its size
limit.

* **timestamp normalisation**: if the inactivity gap since the most recent
recorded visit exceeds a _ZE_LAMBDA dependent tolerance at shell startup, all
timestamps in the database are shifted forward in sync such that the newest
timestamp coincides with the current time, closing the gap. This prevents massive
global score decay during extended periods of inactivity (for example holidays),
while preserving the relative ranking of directories. Stored timestamps do no
longer represent wall clock time but "elapsed activity time": the clock
effectively stops during inactive periods.

* **add db auto-pruning**: db is pruned at shell startup by removing lowest scoring
entries when its size exceeds a threshold (default: 512 entries). The default
threshold is conservative; for typical usage patterns the database is unlikely to
exceed it within the first year or two for typical interactive shell usage.

## v1.1.0 (2026-06-13)
* **smartcase pattern matching**: legacy z.sh implements a strict case-sensitive
pattern matching strategy with a fallback to case-insensitive matching in case no
case-sensitive match is found. ze.sh now uses smartcase matching
(case-insensitive except when pattern contains uppercase characters).

## v1.0.0 (2026-06-13)
Initial release of ze.sh, forked from [z.sh](https://github.com/rupa/z) v1.12.
Primary change: exponential moving sum scoring replacing z.sh's frecency
heuristic. See [Changes from z.sh](README.md#changes-from-zsh) in the README for
the full list.
