# Adversarial review of the three "one ConceptQL specification" seeds (2026-11-03)

Reviewed: claude_stuff/seed-handoff-20261103/1-one-spec.md, 2-docs-as-code.md, 3-examples-for-jde.md (filed in conceptql as conceptql-mhm, mhm.1, mhm.2).
Read-only review. Scratch scripts are in claude_stuff/review-20261103/. The merge experiment ran in a /tmp clone.

The most severe problem: seed 2 rests on the claim that "the code already holds the structural facts". The metadata that the spec would be built from reports wrong upstream counts for most structural operators.

## Verified defects (ranked by damage)

### 1. ConceptQL.metadata reports wrong upstream counts, so a spec generated from it would publish wrong facts (seed 2)

- Seed claim (2, "Why"): "The code already holds the structural facts, because validation needs them: upstream counts, ...". Seed 1, step 8, also assumes this.
- Evidence: metadatable.rb:158 is `min_upstreams: @max_upstreams || 0`, so min always equals max. I loaded the metadata at pin f24667f0 with `Database.new(nil)`:
  - `union`, `first`, `last` and `co_reported` report min=99 max=99.
  - `occurrence` reports min=99 max=99, but occurrence.rb:43 says `allows_one_upstream`. Then occurrence.rb:44 `validate_at_least_one_upstream` overrides it to 99 (metadatable.rb:231-233).
  - `after`, `before`, `during` and the other binary temporal operators report min=0 max=0. Their operands are the `left`/`right` options.
  - `trim_date_end` and `trim_date_start` report max=1 and also have `left`/`right`.
- JDE never reads min_upstreams or max_upstreams (no hits in the frontend or app), so the defect has stayed hidden. A generator would print "Upstream: 99" for union and "no upstream" for before.
- Also, every operator has a generic `label` option, and the binary operators express their operands as the options `left`/`right`. A generator that renders the options naively gives wrong sections.
- Change: add to seed 2 a prerequisite bead that fixes min/max_upstreams and resolves the conflicts between `allows_*` and `validate_*` (occurrence, trim_date_*). Add a test that checks the metadata against validation behavior. State how the generator renders `left`/`right` and `label`. Remove the claim that the code "already holds" the upstream facts.

### 2. The diagram renderer lives in a PRIVATE repo, and moving the build into public conceptql creates a cycle (seeds 1 and 3)

- `gh repo view`: conceptql and conceptql_spec are PUBLIC. jigsaw-diagram-editor is PRIVATE. Its renderer packages are `"private": true` (frontend/lib/conceptql-diagram/package.json and cli/package.json) and are not published.
- conceptql_spec's README already tells public readers to check out JDE (README.cql.md:1555), which they cannot do.
- After the move, conceptql's spec build needs JDE and JDE needs the conceptql gem. That is a circular build dependency. conceptql CI's GITHUB_TOKEN cannot read another private repo.
- conceptql already has its own graphviz diagram builder (script/spec/grapher.rb, `just spec`). JDE seed jde-uo9 recorded that conceptql_spec moved off graphviz to the JDE renderer (commit 9aa5ad4). So going back to graphviz reverses that decision.
- Seed 1 lists this only as "how conceptql's build gets JDE's renderer without a path to a sibling checkout". The question is bigger than a path.
- Change: make it an explicit open decision with these options:
  - (a) Publish the renderer as a public npm package. JDE must agree to make that code public.
  - (b) Vendor a built renderer bundle into conceptql. This has the same licensing question.
  - (c) The README SVGs stay a local-only build step, and CI checks only the data.
  - (d) Go back to graphviz.
- State that seed 3's shipped data must not need the renderer (see finding 9).

### 3. The test data behind the spec's results is unpinned, a ruling already exists, and the seeds have no freshness check (seeds 1 and 3)

- conceptql_spec/docker-compose.yml uses the mutable tag `outcomesinsights/misc:test_data.ignitor`. Its comment says it is "the same image ... as the test_data service in ConceptQL's docker-compose.yml". That is false. conceptql pins `ghcr.io/outcomesinsights/misc:test_data.jumper@sha256:f4275e...` (2026-10-02).
- On titan, `test_data.ignitor` now points to image 4716f16611fa (2.55 GB), created 2026-11-03 14:23 UTC. README commit 33e57e9 was made at 13:16 UTC, so the README's results came from a different image (probably the 3.67 GB one, now tagged `test_data.ignitor.pre-wk6`). The README's results cannot be reproduced from the tag today.
- A ruling already exists. JDE seed jde-c0y.8, "RULED 2026-10-29 ... 1": every spec example "is run against the DuckDB fixture on gdm_wide". conceptql-0eb records that conceptql-p3i did this.
- The README uses Postgres with `slim,gdm_vocabs` on gdm (README.cql.md:1554). Seed 1 lists the data choice as open and does not mention the ruling. The choice also includes the vocabulary schema (gdm_vocabs or ohdsi_vocabs), not only Postgres or DuckDB.
- conceptql's pre-push gate is `ci: lint fmt-check test-both hygiene` (justfile:304). It does not run any spec build. So a code change that changes results can ship in a release next to stale shipped results.
- Bead conceptql_spec-vj2 (the knitter cache ignores the conceptql version) "may disappear" according to seed 1. Inside conceptql it gets worse: the same version string covers many unreleased commits.
- DiagramRenderer#tree (lib/diagram_renderer.rb) catches every error. It then draws the diagram without counts and only prints a warning.
- Change:
  - Name the dataset by digest or checksum, or supersede the jde-c0y.8 ruling explicitly.
  - Add a rule: a release builds the shipped results with no cache, and a gate (CI or pre-push) regenerates the data and fails on a diff.
  - Make a missing count fail the build for shipped data.

### 4. Moving the history in breaks conceptql's lint gate (seed 1, decision 5)

- Demonstrated in a /tmp clone. I merged conceptql_spec into `docs/spec/` with its history (merge -s ours plus read-tree), then ran conceptql's own lint command (justfile:341): `cog check --ignore-merge-commits v0.6.0..HEAD`. It exits 1 at "inital commit". 124 commits are in range. 86 of conceptql_spec's 117 subjects are not conventional commits.
- This fails `just lint`, so the pre-push gate and CI's lint job fail until the next v* tag. The rule says never use --no-verify.
- Other effects of the same import:
  - `git-cliff --unreleased` gains 4 entries from conceptql_spec (`build:` commits are not skipped). One is "build(deps): bump conceptql to 0.6.0", which makes no sense in conceptql's own CHANGELOG.
  - treefmt's mdformat rewrites 1,433 lines of README.md, so fmt-check fails.
  - rubocop finds 25 offenses in the 6 imported .rb files (all safe to autocorrect).
  - The import brings a nested Gemfile that pins conceptql from GitHub `branch: main`. A spec build that runs with it would test the pinned gem, not the working tree. That defeats "one commit carries code and spec".
  - It also brings a nested .beads/, .github/workflows (which never run there), dependabot.yml, mise.toml and .ruby-version.
- The seed also gets the direction of the fork wrong. It says doc/spec.md.cql was "forked from that README in 2016". In fact conceptql's spec dates from its 2014-07-11 initial commit (git log --follow), and conceptql_spec was created from it on 2016-02-01.
- Change:
  - Recommend importing without history. Name the source SHA in the commit body, and archive conceptql_spec, which keeps its history readable. A simpler option that the seed skipped.
  - List what is not imported: Gemfile, Gemfile.lock, .beads, .github, mise.toml, .ruby-version, README.html, possibilities*.
  - Say that the build runs from conceptql's own bundle, with the working-tree lib.
  - Say that the generated markdown goes through treefmt as the last step, as `just spec` does today.
  - Move the open conceptql_spec beads into conceptql's tracker before the archive.
  - Correct the fork history.

### 5. The shipped example data has no path in the gem, and two checks block or miss it (seed 3)

- test/lib/conceptql/spec_path_test.rb:17 asserts `gemspec.files.grep(%r{\Adoc/}) == ["doc/spec.md"]`. So any results file under doc/ fails that test.
- The release workflow's installed-gem check (release.yml:132) verifies only `config schemas doc/spec.md`. A results file that is left off the allowlist is silently missing from the gem, and JDE gets nothing.
- JDE and t_shank install conceptql from rubygems (`"~> 0.6.0"`, the GEM section of both Gemfile.locks). Only the allowlisted files reach them.
- Seed 2 says JDE gets the items "without a new file or reader". Seed 3 needs both a new file and a reader.
- Change: name the file location and a `ConceptQL.<x>_path` API in seed 3. Extend the spec_path test and release.yml's RUNTIME_FILES to cover it.

### 6. The transition order can break conceptql CI and deployed JDE links. The link count in the seed is wrong (seeds 1 and 3)

- test/lib/conceptql/operators/conceptql_spec_test.rb:20 fetches `raw.githubusercontent.com/outcomesinsights/conceptql_spec/main/README.md` during conceptql's CI. If the old README becomes a stub before conceptql's test reads the local file, every conceptql CI run fails.
- The seed says "3 places" in JDE. `git grep` finds 4 code sites:
  - tree-node.js:388
  - routes/algorithms/algorithm/diagram.js:35
  - routes/algorithms/algorithm/edit/diagram.js:52 (missing from the seed)
  - routes/algorithms/new/diagram.js:52
- Also missed:
  - the JDE test frontend/tests/unit/routes/algorithms/algorithm/edit/diagram-test.js:255 (`includes('conceptql_spec')`)
  - JDE AGENTS.md:54
  - conceptql README.md:9
  - 4 links in outcomesinsights.github.io: _posts/2023-04-04-conceptql-crash-course.markdown:14,71 and _posts/2023-07-11-algorithm-library.markdown:72,114
- Deployed JDE keeps the old URLs until a redeploy.
- Change:
  - Fix the facts.
  - Add a required order: the conceptql test reads the local file, then JDE ships the new links, then the old README becomes a link page.
  - Better: keep the old README frozen in full and add a banner, so that the existing `#<spec_id>` anchors keep working.

### 7. `instructions:` texts are mostly input-format hints and are inherited. A third option text exists (seed 2)

- Of the 11 texts, 8 are the input hint 'Enter a numeric value and specify "d", "m", or "y" ...'. Only 3 describe a meaning: episode gap_of, occurrence group_by_date and sum group_by_person.
- Options are inherited (Metadatable#inherited). So 11 texts appear 21 times across operators. For example, temporal_operator.rb:18 gives `within` to every temporal operator.
- Seed 2 wants a meaning text for each option of each operator. That needs either a way to override the text for one option in a subclass, or a redeclared option. The seed does not say which.
- `desc` is not inherited, but options are. Seed 2 does not say whether `returns` and `example` are inherited. An inherited example would name the wrong operator.
- one_in_two_out.rb:24 and :30 already use an option key `desc:`, which is a third text. JDE does not read it.
- JDE passes `instructions` for options but not for arguments (operator-registry.js:85-93), so argument texts would not show.
- JDE shows desc with `{{@model.description}}` (jam-node.hbs:26), which is escaped plain text. So the recommended backticks appear literally.
- Change:
  - Split "how to enter the value" from "what the option means", or rule that one field holds both.
  - Specify inheritance for the new items and an override for one option.
  - Fold the option `desc:` into the new field.
  - Note the JDE changes that are needed.

### 8. The new `hidden` flag collides with an existing, unused `hidden` column (seed 1, decision 3, and bead conceptql-voth)

- config/vocabularies.csv has a `hidden` column with Y in 21 rows. Entry#hidden? and Entry#visible? (entry.rb:111-125) are never called.
- 18 of those vocabularies are published today as vocabulary operators, for example `currency`, `vocabulary`, `domain`, `relationship` and `concept_class`.
- An implementer of voth could wire the CSV flag to the operator flag. The published set would then drop from 119 to 101, which fails voth's own "same 119" acceptance test. If the implementer leaves the CSV flag alone, one word has two meanings.
- Change: state in the seed (and in the voth bead) what happens to the CSV column: delete it, rename it, or map it to the new flag. A mapping needs Ryan's ruling.

### 9. Seed 3 should ship the render tree, not "the statement and the counts"

- conceptql already builds the renderer's input with counts: `ConceptQL::Diagram.render([statement], cdb:, counts: true)` (conceptql_spec lib/diagram_renderer.rb).
- If JDE rebuilt the tree from the statement, it would annotate the statement against its production cdb. Its lexicon can give other warnings than the build did.
- Shipping the tree also removes any need for the renderer at build time for the data (see finding 2).
- Also, some README examples return no records (SNF, hospice, place of service: README.cql.md:308, 316, 1062). They make poor help.
- Change: ship the `conceptql-diagram/v1` tree for each example. Add the rule that an example used as help must return at least one row, or mark the example as not for help.

## Plausible concerns (not demonstrated end to end)

10. **Section size for MCP.** README.md as it is today, split by JDE's own rule (`## ` outside code fences), gives one 44,083-byte section. JDE's spec test (mcp_conceptql_spec_spec.rb, under 40,000 bytes) would fail. Bead conceptql_spec-vvf.2 covers the headings, and it measured Time-oriented Operators at about 38 KB. Seed 2 adds a generated block for each operator, with an example and a result table for every published operator, so that section will grow. Neither seed mentions the 40,000-byte limit or the ruling of about 10,000 tokens (jde-c0y.8). Change: put the limit into seed 2's layout rules.
11. **The published set depends on the database.** CPT4_HCPCS exists only with a lexicon (vocabularies.csv, requires_lexicon). Production lexicons add operators such as cms_place_of_service and medicare_specialty (commit 9cbf3422). jigsaw_builder's .env:391 sets CONCEPTQL_CUSTOM_VOCABULARIES. So "every published operator has an example" must name the set it applies to. Checked: gdm and gdm_wide give the same 119 operators with the same metadata. Change: pin the build's Database (nil lexicon, gdm), and say that operators from a lexicon or a custom file fall under the shared vocabulary section.
12. **JDE side effects of metadata changes.** spec/lib/ember_operator_metadata_spec.rb compares a committed copy of 50 operators' metadata with what is served. Any change to desc, or any new key, fails JDE's suite until someone runs `just ember-operator-metadata`. The metadata is embedded in every page's boot config (boot_config_helper.rb:12), so examples sent in it go to every page. conceptql's doc/metadata.md documents the metadata shape and needs the new keys.
13. **Doc fixes reach JDE more slowly.** Today a README fix is live at once through the GitHub link. After the change, a help fix needs a conceptql release, then a JDE bump, then a deploy. Each doc commit in conceptql also triggers the full test matrix, because paths-ignore does not cover docs. The repo is public, so the hosted minutes cost nothing, but the pre-push `just ci` runs locally every time. The seed presents "help matches the installed version" only as a benefit.
14. **Does the move follow from the reasons?** Mostly yes. With documentation in code, a separate spec repo would ship spec N built from conceptql N-1, so the costs in step 7 are real. The steps that were skipped are smaller: importing without history (finding 4), and data-only shipping without the renderer (findings 2 and 9).

## Seed facts I verified as correct

- 125 operators registered and 119 published at f24667f0 (gdm, `Database.new(nil)`). The 6 unpublished are invalid, from, numeric, dedup, sum and count.
- 36 spec_ids. vocabulary-operator covers 84. Each of the other 35 has exactly one operator. README links against metadata: 36 = 36, with no difference either way.
- nodifier.rb:48 filters on empty categories only. desc plays no part. All 35 non-vocabulary published operators have an explicit desc.
- desc files: 43 by grep and 43 classes with an explicit @desc (2 of those are empty, through no_desc). The seed's "42 (43)" is close enough.
- 11 `instructions:` texts in 6 files.
- Labeled lists: Upstream 13, Arguments 9, Options 13, Returns 10.
- conceptql_spec has 117 commits, the first on 2016-02-01. Both conceptql and conceptql_spec are public.
- ccf966b2 added spec_path. The gemspec allowlist and the release.yml check both require doc/spec.md.
- JDE's slicer splits on `## ` outside fences, and its test limit is 40,000 bytes.
- `just spec` in conceptql runs on the DuckDB fixture. conceptql_spec uses Postgres in Docker and the JDE CLI.
- The README result tables show only codes (source_value), with no licensed descriptions. The data is synthetic (SynPUF), and the same tables are already public in the README. So shipping them in the public gem adds no new exposure, as long as the columns stay the same.

## Not tested

- I did not run a full spec build inside conceptql, JDE's suites, or GitHub CI.
- I did not check whether the Docker Hub tag `outcomesinsights/misc:test_data.ignitor` is public.
- I did not list the operators in production with a real lexicon. That needs read access to a production database.
- I did not find who retagged test_data.ignitor at 14:23 UTC. `habituate who` on the vocabulary and test-data repos would show it.
