---
id: conceptql-spec-6sm
title: Move the ConceptQL spec, operator documentation, example results and diagram rendering into conceptql
status: captured
type: decision
created_at: 2026-11-03T17:11:58.437236+00:00
updated_at: 2026-11-03T17:12:18.104166+00:00
tags:
  - spec
  - conceptql
  - jde
  - diagram
  - migration
relationships:
  - target_id: conceptql-spec-8fv
    rel_type: questioned-by
    created_at: 2026-11-03T17:12:18.101306+00:00
---

Captured 2026-11-03 from a conceptql_spec session with Ryan. This seed and its children record the whole deliberation about moving the ConceptQL specification, operator documentation, example results and diagram rendering into the conceptql gem. Ryan's confirmations recorded here are decisions, NOT permission to build. Beads come after the open questions are answered, and they are handed to conceptql sessions at the end.

An earlier version of this deliberation is conceptql seed conceptql-mhm (with children conceptql-mhm.1 and conceptql-mhm.2), filed in the conceptql repo on 2026-11-03 before the adversarial review. This seed and its children supersede it. The handoff must update or supersede conceptql-mhm so that conceptql has one current record.

## Goal

One source for everything that describes ConceptQL, released with the code that it describes: the specification text, each operator's reference documentation and examples, the example results, and the diagrams. The Jigsaw diagram editor (JDE) shows operator help from the installed gem, so the help matches the conceptql version that runs.

## Decisions (ruled by Ryan on 2026-11-03)

01. There is one ConceptQL specification. conceptql's own authored copy (doc/spec.md.cql) is eliminated.
02. numeric and sum are not public. "We do not yet support numeric or sum in any meaningful way." The spec does not document numeric, sum, count or dedup.
03. Operators get an explicit `hidden` flag that defaults to false. invalid, from, numeric, dedup, sum and count are hidden. Every operator gets a category. (Bead conceptql-voth.)
04. The unused `hidden` column of conceptql's config/vocabularies.csv is deleted, so the word has one meaning.
05. The spec moves into the conceptql repository WITHOUT its git history. The old conceptql_spec repository is archived and keeps its history readable.
06. Each operator's reference documentation lives in its operator class (child seed: operator documentation as code).
07. Each option has two texts: `instructions:` stays the form hint for typing a value, and a new text says what the option does.
08. The spec's example results come from conceptql's DuckDB fixture on gdm_wide. This agrees with the earlier JDE ruling in seed jde-c0y.8.
09. Shipped example results are checked for staleness at release, not at every push. Between releases, main can hold stale results. Ryan accepted that.
10. A fix to help text reaches JDE only after a conceptql release. Accepted.

## Still open (question seeds under this one)

- Diagram rendering: move the JavaScript renderer into conceptql (JDE's recommendation), or make a Ruby renderer the only renderer, with the browser animating between server-drawn SVGs (child seed: server-side Ruby renderer).
- Whether the operator icons and the diagram styles may be public.
- Whether operator examples travel in the metadata that JDE puts in every page, or through a separate file and method.
- Whether to delete conceptql's 2014 doc/"ConceptQL Specification (alpha).pdf" and doc/diagram_0.png (recommended: delete both).

## How the deliberation went (each step and why)

1. Two copies of the spec had diverged. conceptql's copy dates from its first commit (2014-07-11). conceptql_spec was created from it on 2016-02-01. Agents updated both for 0.6.0, separately (conceptql's on 2026-10-29..31, the README on 2026-11-03). Ryan ruled that the README text is the spec.
2. conceptql could not delete doc/spec.md: ConceptQL.spec_path returns it, the gemspec and the release workflow require it, and JDE serves it to agents over MCP, one resource per `## ` section. The first plan was to ship a pinned copy of the README (bead conceptql-gmpe).
3. Pre-sliced spec files were rejected: JDE's slicer already splits one file, and one file keeps the links between sections working.
4. Operator `desc` repeated the README's descriptions. The plan became to derive desc from the README (bead conceptql-o29p).
5. Parsing markdown by convention is fragile, so a YAML file of operator text was proposed. Examples went into it, and then result tables and diagrams were wanted in JDE's help.
6. Two repositories needed a copy step, a pinned commit, and three cross-repo dependencies that bd cannot record. So the spec moves into conceptql.
7. In one repository, a YAML file has no advantage over text in the operator classes, where desc and instructions already live.
8. An adversarial review (docs/reviews/2026-11-03-spec-migration-seed-review.md in conceptql_spec, 14 findings) found that the metadata's upstream counts are wrong, that the renderer is in a private repository, that the test data was not pinned, that importing the history breaks conceptql's lint, and more. Ryan ruled on the points listed above. Each child seed records the findings that apply to it.
9. Diagram rendering: JDE's session recommended moving the JavaScript renderer into conceptql. Ryan proposed that a Ruby renderer draw every diagram on the server, and that the browser animate from the old drawing to the new one. The code supports that idea (child seed).

## Alternatives rejected

- Delete doc/spec.md: breaks spec_path and JDE's MCP resources.
- Ship the spec pre-sliced: breaks links between sections.
- Derive desc by parsing markdown: depends on a convention.
- A YAML file of operator text: useful only while the spec and code are in separate repositories.
- Store result tables by hand: they would differ from what conceptql returns.
- Import the spec's history: 86 of 117 commits are not conventional commits, so conceptql's `cog check` fails until the next tag.
- Publish numeric and sum: ruled out.
- A Ruby renderer in addition to the JavaScript renderer: two renderers of one picture (JDE seed jde-uo9 chose one renderer).
- Keep the renderer only in JDE: the public spec's images could not be rebuilt from public code.

## Beads this changes

- conceptql_spec-vvf and its children vvf.1 to vvf.5 (this repo): reshape. vvf.1's content port still matters, because conceptql's doc/spec.md.cql has content that the README lacks.
- conceptql-gmpe (ship a pinned README copy) and conceptql-o29p (derive desc from the README): superseded by the move and by documentation as code.
- conceptql-voth (hidden flag): add decision 4 (delete the CSV column).
- conceptql_spec-vj2, -oa9, -201 (knitter cache, --clean, mdl pin): disappear with this repository's build. Move any that still apply.
