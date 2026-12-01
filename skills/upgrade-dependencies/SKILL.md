---
name: upgrade-dependencies
description: >-
  Runs a dependency upgrade round for a project: lists every available upgrade (including majors
  the project has pinned against, and runtime versions such as Ruby or Node), lets the human pick
  from a selection table, then does the chosen upgrades commit by commit. Reads changelogs so
  that config and code follow the version bump, re-bases copied-in config files on the library's
  current template while keeping the project's customizations, adds the tests an upgrade lacks
  before making it, verifies each commit (with screenshots where the look could change), and
  hands over a summary of what the human still has to do. Use when the user asks to upgrade or
  update dependencies, libraries, gems or packages, to run `bundle update` or `pnpm update`, or
  to check what a version bump needs besides the new number.
# Names the session on the human's next prompt, unless they named it already.
hooks:
  UserPromptSubmit:
    - hooks:
        - type: command
          once: true
          command: >-
            python3 -c 'import datetime, json, sys;
            named = json.load(sys.stdin).get("session_title");
            title = "upgrade dependencies " + datetime.date.today().isoformat();
            named or print(json.dumps({"hookSpecificOutput": {"hookEventName": "UserPromptSubmit", "sessionTitle": title}}))'
---

# Upgrade dependencies

The human wants the project's dependencies brought up to date without surprises: in commits that
can be reviewed and bisected, with the application's config and code following the new versions,
and with the human choosing which upgrades happen. You do the discovery and the work; the human
makes the choices at two pauses and gets a summary at the end.

## Dependency check

This skill uses other skills from triskweline/skills. Your harness may announce only some
of the installed skills to you, so check which of them are installed by looking in its
standard skill locations. A skill you do not find there is missing.

| Skill | Role in this skill |
| --- | --- |
| `/work-in-branch` | Puts the upgrade commits on a feature branch before the first change. |
| `/pass-all-checks` | Enumerates the project's checks during discovery and runs the full suite on the final tree. |
| `/self-review` | Reviews the hand-written changes (config alignment, code adaptations) before the hand-off. |
| `/effective-rails-testing` | Picks the kind of test to add before an upgrade when the project is a Rails app. |

If all are available, say nothing about it and go on. For each missing skill, say in one
line that it is missing and what you use instead: another skill you have that fills the
role, or that you do the step yourself. Then continue. Where this skill's instructions name
a missing skill, use your substitute for the rest of this run. Do not ask whether to install
or what to substitute, and never install anything yourself.

## Rules

These rules shape every round. The phases below only spell out how to follow them.

- **Minor and patch upgrades stay together in one sweep commit.** Nobody reviews thirty
  one-line bumps separately. Small follow-ups stay in the sweep commit: a renamed setting, two
  files with style fixes after a linter update.
- **Follow-up work, not the version number, earns an upgrade its own commit.** An upgrade whose
  follow-up work is more than a few small edits gets its own commit: a generator run,
  migrations, a config file re-based on a new template, code changes beyond a handful of lines,
  even when the version is a minor one. Majors that need nothing but a lockfile change or a
  range bump share one commit outside the sweep (`Upgrade to json 3, prism 2 and rouge 5`); a
  bisect that lands there has only those few to try. Upgrades that only work together share a
  commit, e.g. a library and the plugin that needs its new major, and a code change made only
  for an upgrade (moving to the API the new version keeps) goes into that upgrade's commit.
- **Majors are offered, never forced.** Offer every available major, including the ones the
  project's manifest pins against (`~> 1.2`, `^1.2.0`): a pin alone is not a reason to skip.
  A comment next to the pin that gives a reason *is* worth surfacing; the human decides.
  Each major is a separate choice.
- **Tests come before the upgrade.** Before each upgrade that has a row of its own, and before
  each notable bump in the sweep (see Phase 3), check whether the project's tests exercise how
  it uses that library. Where meaningful coverage is missing, add it in a commit before the
  upgrade, so the tests pass on the old version and then prove that the new one did not break
  anything. Add only what an upgrade could break, not a test suite for the library. A test that
  only proved the upgrade and has no use afterwards is listed in the hand-off; the human
  decides whether it stays.
- **The version number is not the upgrade.** Read the changelog or upgrade guide between the
  old and the new version, and make the project follow it: renamed settings, changed defaults,
  removed APIs, new generators, new migrations. A config file that an installer once copied
  into the project is re-based on the library's *current* template, with the project's own
  customizations re-applied, so that the next upgrade can start from a known shape again.

## Phase 1: Discover

Find out what the project has and what it could get. Change nothing yet.

**Package managers and runtimes.** Find every manifest with a lockfile (e.g. `Gemfile` and
`Gemfile.lock`, `package.json` and its lockfile) and every place a runtime or tool version is
pinned: version files (`.ruby-version`, `.nvmrc`, `.node-version`, `.tool-versions`,
`mise.toml`), a `packageManager` field, every stage of every Dockerfile, container images in the
CI config, and the setup instructions in `README.md`, `CLAUDE.md` or `AGENTS.md`. Keep that list
of pin locations; a runtime upgrade has to touch all of them.

**Cooldowns.** Check what minimum release age each package manager is configured with (e.g.
pnpm's `minimumReleaseAge`, Bundler's cooldown setting). If none is configured, hold back
releases younger than a week and say so in the round notes (see Phase 2).

**Candidates.** List outdated dependencies per package manager, without restricting the output to
the declared ranges (e.g. `bundle outdated` without `--strict`, `pnpm outdated`). For every
candidate, find out which of these it is:

- a minor or patch upgrade within the declared range: part of the sweep,
- a major, or an upgrade that is likely to need substantial follow-up work: a row of its own.
  Likely means the library ships generators, migrations or config templates, or the project
  holds a file that its installer generated (an initializer, a config file, a CI template),
- blocked by another dependency's constraint (e.g. gem A requires B `< 6`): held back until
  that owner relaxes; show it with the blocker's name,
- in a cooldown: held back until the date it becomes available; show that date.

Minor and patch updates in a cooldown may share one held-back row that lists each with its date,
but only those without a security fix. A held-back update with a security fix always gets a row
of its own, so that the human can include just that one.

For a runtime or tool (Ruby, Node, the package manager itself), look up the newest patch of the
release line the project is on and the newest release line, and offer each as a row. A release
line is the version that may break things: Ruby's minor versions (3.4, 4.0), Node's majors (22,
24). For Node, the newest line is the newest LTS.

**Security relevance.** The outdated listings show version numbers only, so look for security
fixes separately:

- Run the audit each package manager offers against the lockfile (e.g. `pnpm audit`,
  `npm audit`, `bundle-audit check --update` when the project has bundler-audit). They report
  published advisories with the fixed version.
- Where the project has no audit tool for a package manager, the GitHub advisory database
  answers the same question without installing anything:
  `GET https://api.github.com/advisories?ecosystem=rubygems&per_page=100&affects=rack@2.2.26,nokogiri@1.18.0`
  lists the advisories that affect those versions. Without `per_page` it returns only 30, and a
  longer list continues on the page that the `Link` header names. Check a hit's source
  repository before you report it: unrelated projects can share a package name.
- When a hosting platform CLI is configured (`gh`, `glab`), read the repository's dependency
  alerts there.
- For runtime candidates (Ruby, Node, the package manager) and for every release younger than
  the cooldown, read the release announcement or changelog. An advisory is often published days
  after the fix, so a fresh release can carry a security fix that no advisory names yet.

Check every package, not every row: each one in the sweep and each held-back one, too. Mark
what you find with the security mark (see Phase 2), also on held-back rows: the human may
decide that such a fix is worth bypassing the cooldown for, and needs to see it to decide. When
neither an audit tool nor the advisory database is available, say so in the round notes, so the
human knows security relevance was not checked. Do not install an audit tool for this.

For each security fix, judge whether the application is affected, and give a short reason:

- *likely affected*: the project uses what the fix concerns (the function, the parser, the
  config option) in code that runs in production.
- *likely not affected*: only with evidence, e.g. the package is a development or test
  dependency, the vulnerable function is never called, or the feature is switched off.
- *unclear*: everything else, including a fix described too vaguely to check against the code.

A wrong *likely not affected* can talk the human out of a fix they need, so when in doubt,
write *unclear*.

**License changes.** Look up the declared license of each row's target version in the registry
metadata. Where it differs from the installed version's, mark the row with the license mark (see
Phase 2). Transitive packages and the sweep follow in Phase 3.

**The project's checks.** Use the `/pass-all-checks` skill's enumeration step to learn the
project's linters, test runners, license check and asset build, and how the project runs them.
Run the fast ones (linters, JS tests, build) once before changing anything, so that a failure
later is known to be new. A check that already fails goes into the round notes; leave it alone
unless the human asks you to fix it.

## Phase 2: Select

Print the candidate table and let the human choose. Every row that is not held back starts
undecided.

```
| # | | Upgrade | From → To | Notes |
|---|---|---|---|---|
| 1 | ❓ | Ruby | 4.0.6 → 4.0.9 | pinned in .ruby-version, Dockerfile (2 stages), CI image |
| 2 | ❓ | Node.js | 24.18.0 → 24.22.1 | **security:** CVE-2026-NNNNN, likely not affected (Node only builds assets); .nvmrc, Dockerfile asset stage |
| 3 | ❓ | Sweep: minor and patch updates | 23 gems, 14 packages | **security:** rack GHSA-aaaa-bbbb-cccc, likely affected (app accepts multipart uploads); notable: rails 8.1.3 → 8.1.4, view_component 4.16 → 4.17 |
| 4 | ❓ | good_job | 4.19 → 4.22 | minor, but ships 20 update migrations and a renamed setting |
| 5 | ❓ | vitest | 4.1 → 5.0 | major; migration guide lists changed defaults |
| 6 | ❓ | ransack | 4.3 → 5.0 | major; Gemfile pins `~> 4.0` with comment "5 breaks our sort helper" |
| 7 | ❓ | acme-charts | 2.3 → 2.4 | **license:** MIT → BUSL-1.1 |
| 8 | ⬜ | rubyzip | 2.4 → 3.0 | blocked: license_finder requires `< 3` |
| 9 | ⬜ | makandra-rubocop | 17 → 18 | cooldown until 2026-10-29 |
| 10 | ⬜ | acme-zip | 3.7.0 → 3.7.1 | **security:** GHSA-cccc-dddd-eeee, likely affected (app builds ZIP exports); cooldown until 2026-10-27 |
| 11 | ⬜ | Minor and patch updates in cooldown | 6 packages | eslint 10.16.0 (2026-10-26), autoprefixer 10.7.1 (2026-10-27), puma 8.1.4 (2026-10-28), … |

❓ undecided · ➕ do · ➖ skip · ⬜ held back

- No cooldown configured; releases younger than 7 days are held back.
- Security not checked for npm: no audit tool, advisory database unreachable.
- Already failing before this round: stylelint (2 files). Left alone.
```

Two marks lead the notes wherever they apply, in bold so that they stand out:

- **security:** with the IDs of the advisories the upgrade fixes (CVE or GHSA), or, where no
  advisory exists yet, a short quote from the release notes (`release notes: "fixes XSS in
  [up-follow]"`); each with whether the application is likely affected and why (see Phase 1),
- **license:** with the old and the new license (`MIT → BUSL-1.1`), for every change, also one the
  project's license tooling already permits.

On the sweep row, name the package with each mark. A mark stays on its row in every reprint of
the table, in the report and in the final table.

What concerns the whole round rather than one row goes into round notes, one line each, under
the legend: a default cooldown, security relevance that could not be checked, checks that
already failed before the round. Leave the block out when there is nothing to say. Never put
such a note above the table, where it scrolls out of view.

The icons while the human chooses:

- ❓ undecided. Every row that is not held back starts here; the notes column may carry your
  recommendation, the icon may not.
- ➕ do it.
- ➖ skip it this round.
- ⬜ held back (blocked, in cooldown). Not asked about, but the human may include it anyway,
  e.g. for a security fix inside the cooldown. Then do what it takes and say so in the
  summary: for a cooldown, the package manager's exception mechanism or the exact version; for
  a block, also upgrading or replacing the blocker, which Phase 3 checks like a row of its own.

After `go`, the icon of a ➕ row tells what happens to it:

- 💬 waiting for the human: a numbered decision in the Phase 3 report, or a row that grew in
  Phase 4. The notes say what is asked. Once answered, the row goes back to ➕ or on to ❌; a
  row the human skips at the Phase 3 pause becomes ➖.
- ✅ done: committed. Phase 5 can still turn it into 💬 or ❌ when a failure cannot be fixed in
  its commit.
- ❌ not done: settled that it will not happen this round, by the human's answer or because
  nothing would make it work. The notes say why.

➖ and ⬜ rows keep their icons. Under every table, print a legend line: while the human
chooses, with the four choosing icons; from then on, with the icons the table shows.

When the human or their instructions ask for other icons, use those, in the legend too.

The human decides rows by typing row numbers:

- A bare number, `+1`, `do 1`, `yes 1` or similar includes a row (➕).
- `-1`, `skip 1`, `drop 1`, `no 1` or similar skips it (➖).
- Lists and ranges work: `1 3 5`, `2-4`, `-6 -7`.
- `rest +` or `rest -` decides every undecided row at once; `all` and `none` are the same for
  every row that is not held back.
- `go` starts the work. It is only valid when no undecided row remains; otherwise re-print the
  table and ask about the undecided rows.

Anything else is prose and gets a prose answer, e.g. a question about what row 4 would change.
Re-print the whole table with its legend and round notes after every reply, table first and your
text after it; assume anything printed before the table scrolls out of view. Row numbers are
stable for the whole round, also in the summary at the end.

The human may turn a row into a replacement: another library instead of the new version (a fork
with an acceptable license, a different test runner). Treat it like a major, with its own commit
and tests first. When the human points at another of their projects that already did the same
migration, use it as the reference for config, versions and CI.

## Phase 3: Check

For every included row, find out what the upgrade needs besides the version number, and report it
before changing anything.

**The sweep first.** Compute the sweep before anything else, in a scratch worktree or with the
lockfile reset afterwards, so that the project stays unchanged until Phase 4; the paragraphs
below use its result. Check it for two things the human has not chosen. A new major, because a
range allowed it or a transitive dependency did: hold it back, compute the sweep again, and add
the major to the table as a row of its own. A release younger than the cooldown, transitive ones
included: where the package manager does not enforce the cooldown itself, hold each such package
at its newest release outside the cooldown. Hold back in the lockfile, e.g. by constraining the
package only while you resolve, so that no pin stays in the manifest for a hold that ends within
days. Both show up in the report below.

**Notable bumps in the sweep.** Skim the sweep's lockfile diff for notable bumps: the framework,
libraries with generators or migrations, anything whose minor releases are known to carry
deprecations. Check them like a row, as described below. Small follow-ups (a renamed setting, a
few style fixes) are made in the sweep commit and listed in the report. When a sweep item turns
out to need substantial work, take it out of the sweep and give it a commit of its own; say so
in the report.

**Read before you bump.** Read the changelog, release notes or upgrade guide for the range
between the project's version and the target. Look for: renamed or removed settings, changed
defaults, removed or changed APIs the project uses, new or changed generators, new migrations,
new required peer dependencies, and new runtime requirements (`engines`,
`required_ruby_version`). Also check what a direct upgrade drags along: a transitive major that
rides in with it (e.g. a linter pulling in a new major of a parser) is checked as part of this
row, not as a row of its own.

**Other dependencies count, too.** A changed behaviour can break another library that relies on
it, not only the project's own code: an upload library whose records now copy their files on
`#dup` breaks the counter cache gem that compares each record with a `#dup`. Where a change adds
work on a hot path (a request, a sign-in, a bulk job), measure it.

**Rows that touch each other.** A resolver accepts combinations that break at runtime, e.g. the
old version of a plugin with the new major of the library it calls. For included rows that
depend on each other, check that the old version of one works with the new version of the
other. Where it does not, that fixes the commit order, or the two share a commit.

**Test coverage.** For each included row and each notable bump in the sweep, find the tests that
exercise the project's use of the library, and name the behaviour an upgrade could break that
nothing tests. Draft only the tests needed to prove the upgrade; they go into a commit before
it. In a Rails project, use the `/effective-rails-testing` skill to pick the kind of test.

**What could look different.** For each included row, name what the upgrade could change in how
the application looks, and how you will check it in Phase 5: renamed or redrawn icons, changed
SVG or HTML output, a new version of a CSS framework. Behaviour a human would otherwise click
through (a replaced editor, a changed form widget) gets a test instead, under the tests-first
rule.

**License changes.** For every included row and the sweep, transitive packages included, compare
each package's declared license before and after: with the project's license tool, or from the
packages' metadata where it has none. Mark every change on its row (see Phase 2). A new license
that the project's license tooling already permits needs nothing more. A new identifier for the
same license (e.g. its SPDX name) may get a permit, with a reason that says so. Every other
change is the human's decision: a license the tooling does not permit, or any change in a
project without license tooling. Put it in the report as a numbered decision, and never permit
a new license yourself.

**Copied-in config files.** When the project holds a file that the library's installer generated
(an initializer, a config template, a CI snippet), re-base it instead of patching it:

- Get the template of the *installed* version (from the installed package, or by fetching that
  version) and diff it against the project's file. The diff is the project's customizations.
- Take the template of the *target* version and re-apply exactly those customizations.
- Drop blocks an upgrade generator appended under an "added by" banner once their content is in
  the template's own place. Stale comments about old defaults go, too.
- Run the library's own status or check task afterwards, when it has one, to confirm the config
  mentions every setting it expects.

**Generators and migrations.** Run a generator with its dry-run flag (`--pretend`) first and read
what it would do. Note whether the migrations it adds are guarded and idempotent, and whether
they need anything on deploy.

**Report, then pause.** Print the table again, with 💬 on each row that has a numbered decision,
then one block per included row saying what the upgrade needs: nothing but the bump, or the
config changes, code changes, generator runs, migrations, tests to add, visual checks and
license changes that you found, each in one line. Keep it short, the report is for deciding:
list the decisions the human has to make, numbered and with your recommendation, and give
details when asked. Ask together for the permissions the work will need: new dependencies, a
tool for the visual checks that the project lacks, and whether you may push the branch (e.g. so
that CI runs the suite), unless the human's instructions or the project's already settle that.
The human may still skip rows here, or ask questions. Go on when they confirm.

## Phase 4: Apply and commit

Before the first change, use the `/work-in-branch` skill.

**Order.** Runtime and tool upgrades come first, each as its own commit, so that every later
commit is verified with the toolchain it declares. Then the sweep. Then the other rows, in
dependency order: a library before the plugin that needs its new version (e.g. a bundler before
a bundler plugin), a linter before the cops that come with it.

**Tests first.** A row's new tests come in a commit right before it; tests for a notable bump in
the sweep come right before the sweep. Run them green on the old version. For a test you expect
the upgrade to break, bump the version without the fix, watch the test go red, then make the
fix.

**Making an upgrade.** Change the declared range in the manifest and let the package manager
resolve conservatively (e.g. `bundle update <gem> --conservative`, `pnpm update <package>`),
rather than adding the package anew: an add command can move a dependency between sections
(`dependencies` to `devDependencies`), which breaks image builds that install without dev
dependencies. Check the manifest diff for exactly that before committing.

**The sweep as reported.** Apply the sweep as computed in Phase 3, with its holds. Should its
resolution now bring along a major or a release inside the cooldown that was not there before,
hold that back too.

**When a row grows.** When an upgrade turns out to need much more work than the Phase 3 report
said (code changes across many files, a dependency it breaks, a migration that rewrites data),
stop that row, set it to 💬 and leave its commits out of the branch. Finish the rows that do
not depend on it, then ask the human about it with what you found.

**Progress.** After each row, print one line with its icon, its row number, its place in the
order of work and its name. A 💬 or ❌ line ends with a short reason. A row's test commits get
no line of their own. With row 2 skipped:

```
✅ #1 (1/5) · Ruby 4.0.6 → 4.0.9
✅ #3 (2/5) · Sweep: minor and patch updates
💬 #4 (3/5) · good_job 4.19 → 4.22 (needs your input: a migration rewrites data)
✅ #5 (4/5) · vitest 4.1 → 5.0
❌ #6 (5/5) · ransack 4.3 → 5.0 (5.0 breaks sorting; the fix is not released yet)
```

**Runtime upgrades.** Touch every pin location from the discovery list in one commit, including
Dockerfile stages, the CI image reference and the docs. When the CI image is built from a
Dockerfile in the repo, bump its tag and tell the human in the summary that the image needs a
rebuild and push before the branch can go through CI; until then CI may silently run the old
runtime.

**Commit messages.** Follow the project's conventions. Without any:

- `Upgrade to <library> <version>` for a single upgrade, naming the major for a major
  (`Upgrade to vitest 5`) and the minor otherwise (`Upgrade to good_job 4.22`),
- `Upgrade to <a> <major>, <b> <major> and <c> <major>` for majors that share a commit,
- `Update dependencies` or the sweep command itself (`bundle update && pnpm update`) for the
  sweep.

Name the library correctly; re-read the subject against the manifest. Write a subject line
only, unless a reader searching the history needs a reason that is written nowhere else. How
you made a change (a cooldown exception, a tool you used) goes into the summary, not into the
commit.

**Shared history stays as it is.** A commit that is already on the main branch, or on a branch
colleagues work from, gets a follow-up commit with a clear subject, never a fixup. Rewriting an
unpushed branch is fine; after any scripted rewrite (`rebase`, `cherry-pick`), check that the
branch still holds every commit it should.

**Sanity checks before each commit:**

- New migrations sort at or near the end of the migrations directory. A generator that copies
  migrations under the library's own timestamps puts them before the project's install
  migration, which fails on a database that has not run the install yet.
- The manifest diff shows only range changes, no section moves.
- After a build-tool upgrade, the build output is compared with the output before (byte-identical
  apart from hashes, or differences you can explain).
- The license check still passes. A license change that shows up only now is handled as in
  Phase 3; one that needs the human's decision stops its row, as when a row grows.
- New required peer dependencies are satisfied; the package manager's peer check is clean.
- A changed default that lives outside the repo (an environment variable on the servers, a
  hostname the callback URLs now use) goes into the summary for the human.

## Phase 5: Verify

Every commit must stand on its own, so that `git bisect` and partial reverts work.

**Per commit:** check out each commit in its own worktree with the runtime versions that commit
declares, install dependencies from the lockfile, and run the fast checks from discovery:
linters, JS tests, license check, asset build. Worktrees run in parallel; where worktrees are not
available, a scratch clone of the repository does the same. Fix a failure in the commit that
caused it (amend or fixup into it), not in a trailing fix commit; when that is not possible,
the row's ✅ becomes 💬 or ❌, with a progress line saying so. After regrouping commits
(squash, fold, reorder), compare their trees (`git log --format=%T`) with the trees you already
verified: a commit whose tree passed before needs no new run.

**Then review** the hand-written parts (config alignment, code adaptations) with the
`/self-review` skill, and fold the valid findings back into their commits. Re-run the fast
checks for every commit whose tree changed.

**Visual checks:** check each item Phase 3 named yourself, on the reviewed commits. Start with
what needs no browser: for an icon library, check that every icon name the project uses still
exists in the new version (a missing icon usually renders as nothing and raises no error), and
compare the old and new SVG source of each. Where only rendering shows the difference, take
screenshots on the commit before the upgrade and on the upgrade commit, with the same browser,
viewport and data, and with animations off. Reach pages behind a login, or pages that need
records, through the project's own browser test setup (Capybara, Playwright, Cypress). Keep the
screenshots out of the repository. Compare each pair by pixel diff with a small threshold, since
fonts and antialiasing vary slightly between runs, then look at every pair that differs. Fix a
breakage in the upgrade's commit, name an intended change (a redrawn icon) in the summary, and
hand the human the before and after image of anything you cannot explain. After a fix, re-run
the fast checks for that commit.

**On the final tree:** run the full suite through the `/pass-all-checks` skill. It comes last so
that no later fold invalidates it. For a small suite you may run it per commit instead.

## Phase 6: Hand off

Print the final table, in which every ➕ row has become ✅, ❌ or 💬, with its legend and round
notes, then a summary with these parts:

- **Commits**, oldest first, each with one line on what it changed beyond the version number.
- **What the human still has to do**: answer the open questions of the 💬 rows; look at the
  visual differences you could not explain, with their before and after images; decide about
  tests that only proved an upgrade; install the new runtime locally, run the install command
  for their own environment, rebuild and push a CI image, set or rename an environment variable
  on the servers, confirm a hostname, push the branch if you did not. Say plainly what you
  could not verify (image builds, CI, deploys) and what would confirm it.
- **Held back**: rows the human skipped (➖), rows not done (❌) with the reason, rows in
  cooldown with the date they become available, rows blocked by another dependency with the
  blocker's name. Suggest when to run the next round.

## Begin your work

Now discover the project's package managers, runtimes, cooldowns and candidates, and print the
selection table.
