# IgnoreTrailReceipt

[配布ZIPをダウンロード](./IgnoreTrailReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


**Restore intended Git ignore behavior without losing the winning rule or reopening a whole ignored tree.**

日本語（配布ZIP内: `README.ja.md`） · MIT · free offline Python 3.10+ standard library and installed Git (tested Git 2.56.1 / cloud Linux). No package installation, network, credential, account, existing repo or global configuration access. Each check creates and removes only its own fresh synthetic temporary repository.

## Why

`build/` excludes the parent directory, so a later `!build/keep.txt` cannot re-include the child. `build/*` excludes contents while leaving the parent traversable, which can allow a suitable negation. A nested `.gitignore` also cannot override an excluded ancestor that Git never traverses. And tracked files remain tracked even if the raw ignore rules would exclude them. Looking only at final ignored/nonignored status misses changes in precedence, source lines and the index distinction.

IgnoreTrailReceipt compares old and candidate typed rule slots on fixed synthetic layouts and tracked-file subsets. It records actual path classification, raw rule winner, normal winner and blocking ancestor. Select old observations to restore and candidate observations to protect; find the fewest explicitly permitted slot edits satisfying both across fixtures.

## Start here

```sh
python3 ignore_trail.py plan examples/01-parent-exclusion-blocks-negation.json --out receipt.json --export repaired
python3 ignore_trail.py check examples/01-parent-exclusion-blocks-negation.json receipt.json
python3 ignore_trail.py probe repaired/recipe.json --out replay.json
python3 repaired/replay.py repaired/recipe.json
```

Example 01: files `build/keep.txt`, `build/x.txt`, `build/deep/y.txt`. Old rules `build/*` and `!build/keep.txt`; candidate `build/` and the same negation. The candidate excludes the directory itself and keep.txt is ignored despite the negation. Restoring keep.txt's old `visible` classification and protecting x.txt's candidate `ignored` classification requires changing exactly the first slot back to `build/*`. Score `[1,11]`. Actual receipt and standalone Git output in `walkthrough/receipt.json` and `walkthrough/native.json`.

Example 18: `a.log` is tracked, old `*.log` applies raw, while candidate has no rule. A selected raw-rule target restores `*.log` without changing the tracked classification. Normal `check-ignore` continues not to show the tracked path's rule, while `--no-index` exposes it. Actual receipt `walkthrough/tracked-receipt.json` (score `[1,6]`). This is an ignore-rule migration aid, **not a security boundary** or a guarantee that particular files will never enter Git history. Example 02 is locked, 26 conflicts across fixtures, 27 locks the desired rule source: all hold. 34 synthetic contracts indexed in `examples/index.json` with exact expected statuses and scores.

## Contract JSON (version 1)

- `fixtures`: 1–4 named layouts (`[A-Za-z][A-Za-z0-9_]{0,23}`). Each `files` array 1–40 distinct safe existing synthetic file paths, `tracked` subset (can be empty). Paths relative to a synthetic root, <=100 characters, 1–6 components of 1–24 ASCII characters (`A-Za-z0-9_.!#-`), no `.`/`..`, absolute paths, file-vs-directory collisions, `.git`, `.gitignore`, `.gitattributes`, `.gitmodules`, `.gitconfig` components. No actual file contents or paths are read; files are generated with fixed dummy text. Add tracked files to the temporary index with force exclusively in that synthetic repo; no commit.
- `scopes`: 1–12 rule sources keyed exactly `.git/info/exclude`, `.gitignore`, or a safe nested path ending `/.gitignore`. Directories exist in the synthetic layout, including any added for rule files; cannot collide with fixture files. Each source has a list of rule slots, 1–48 slots total across all sources. Each slot is `{"old":string|null,"choices":[string|null,...]}` with 1–8 distinct permitted alternatives, candidate first. Singleton locks the slot. Null omits the line; empty string is a blank physical line; comments also count. A replacement can change the physical line numbers of later rules. All scope files are created only within temp repos (zero active lines writes an empty file; file presence itself is outside the contract).
- Supported pattern subset: printable ASCII, <=80 characters. Empty or `#` comment; leading `!` negation; leading escape `\!` or `\#` for a literal initial bang/hash; ordinary literal characters `A-Za-z0-9_.!#-`, `*`, `?`; `/` to delimit components, optional leading `/` anchor, optional trailing `/` directory-only marker; complete `**` components for recursive paths (nonadjacent globstars). No other escapes, byte/character classes, spaces in active patterns, backslash-escaped trailing spaces, `**` embedded within a component, or invalid path traversal. Case-sensitive. The subset still covers common build-output exceptions and extension/path patterns.
- `targets`: 1–1000 unique `(fixture,path,metric)` entries on declared fixture files. Example `{"fixture":"Main","path":"build/keep.txt","metric":"classification","target":"old"}`. `old` restores old value; `current` protects candidate baseline. Metrics:
  - `classification`: `tracked`, `visible` (untracked, not ignored), `ignored` (untracked, ignored), `tracked`: fixed index membership boolean.
  - `raw_ignored`: boolean from rules when ignoring the index (`--no-index`); `raw_rule`: winning verbose rule even if negative, or null for no match. Rule has `source`,`line` (1-based physical line), `pattern` (original line text), `negated` boolean.
  - `default_rule`: normal index-aware rule; tracked files report null. `blocked_by`: first excluded ancestor directory in the raw view, or null (root is not a path). It uses existing directory names without trailing slash in the Git query to avoid alternate directory-query spelling. A negative matching rule is recorded even when path is visible.

## Independent model / optimization

For each file, walk its directory prefixes from root. At each node compute the last matching rule in info exclude, root ignore, then more-specific ancestor-scope ignore files. When an ancestor is positively excluded, stop and report the ancestor's rule for the path; no nested rule below the blocked directory is evaluated. Else evaluate match on the leaf. Literal/basename wildcards use independent component regex; `**` uses recursive component matching, terminal `/**` requires a descendant. Check actual Git for every explored distinct fixture/rule configuration. Actual normal/raw `check-ignore -v -n -z` and `ls-files --others`/`--ignored` with `--exclude-standard` are measured; setup confirms actual index. The independent test oracle uses **porcelain status** for classification, sparse verbose and nonverbose check-ignore for rule/ignored data, with isolated repos. It does not import the model's matching functions. Any disagreement fails closed.

Search permitted alternatives in increasing number of edited `(scope,slot)` positions (zero-based slot; not minimal byte diffs). At first feasible depth compare all candidates there; minimize changed `(fixture,path,metric)` observations against the baseline, then lexicographic choice-index order (scope name sorted, slot order, fixed slots omitted). All selected targets hard; unrequested observations are soft costs. Cache limited to 128 fixture/rule configurations. All results conditional on the tested subset and explicit fixtures/choices, not general repository equivalence.

Statuses: `match`, `repair`, `hold_infeasible`, `hold_cap`. Cap (`--cap` reduces the default maximum 10,000 evaluations including baseline) stops search before proof and never exports a tentative repair. Holds exit 0 with JSON status, malformed inputs/runtime disagreement exit 2. JSON/receipt maximum 16,000,000 bytes. Existing output files/dirs are never overwritten. `check` recomputes including canonical JSON contract SHA-256 and Git version; this is reproducibility, not a signature.

Export creates `recipe.json`, `observations.json`, `replay.py`. The standalone `replay.py` actually initializes isolated synthetic repos with the recipe's rules, not a mock. It requires neither original contract nor planner/model and contains its own input validation. `probe` also matches model and real Git. File layouts and tracked sets are fixed; no actual `.gitignore` file or index is touched outside created temp repositories, no arbitrary Git operations supplied by user input. Review selected rule lines manually before application to a real project.

## Verification

```sh
python3 -B tests/oracle.py
python3 -B tests/matrix.py
python3 -B tests/release.py
```

- Independent Git exhaustive oracle: 174 contracts, 2,487 combinations (1,635 feasible), 3,902 native fixture/rule profiles, 15,536 path observations / 93,216 metric observations. 48 binary rule slots (`2^48` nominal), 49 evaluations to certify one edit; cap 48 holds.
- Boundary matrix: 3 layouts, 1,134 profiles, 19,656 path observations / 117,936 metrics matched three ways. Includes 2,461 ancestor-blocked observations, 1,177 negative winners, 1,512 tracked observations, deep globstar, anchoring, literal !/#, blank and comment lines, source precedence, case and hidden filenames.
- CLI 34 examples: 30 repair, one match, three hold; 31 standalone probes + 31 real Git replays, 33 fixture profiles, 102 path / 612 metric observations. 42 negative tests including path traversal, reserved repo paths, malformed patterns, duplicate targets/choices, receipt tamper, and overwrite refusal; two cap holds (including cap after one feasible candidate before same-depth proof). Machine results in `verification/`.

## Primary sources / existing functionality

- [Git gitignore](https://git-scm.com/docs/gitignore) documents precedence, parent-directory exclusion, path anchors, negation, slash and wildcard behavior. [git-check-ignore](https://git-scm.com/docs/git-check-ignore) exposes the winning rule, physical source line, --no-index vs normal and nonmatching output.
- [git-ls-files](https://git-scm.com/docs/git-ls-files) provides index/untracked/ignored enumeration and standard exclusions; [git-status](https://git-scm.com/docs/git-status) provides porcelain classification. Those native inspection tools are not replaced. This project adds bounded old/current comparing, specific restore/protect observations, minimum permitted line-slot repair across synthetic layouts, and reproducible replay evidence.

## Scope

Case-sensitive bounded ASCII paths, ordinary files/directories only, supported pattern subset above. No symlinks, submodules, nested repositories, worktrees, actual user global excludes, core.ignoreCase=true, attribute rules, arbitrary Unicode/space paths, escaped trailing whitespace, character classes, embedded globstars, command-line excludes, pathspec parsing, nonexistent-path queries, direct directory spelling variants, repository migration or secret scanning. Ignore rules cannot remove already tracked files; manually review Git history and publication scope. No general equivalence on unseen paths, Git versions/filesystems, performance, market demand or revenue claim.
