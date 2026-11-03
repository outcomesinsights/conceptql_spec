---
id: conceptql-spec-6sm.4
title: 'Where the diagram renderer lives: the private JDE renderer cannot serve a public conceptql build'
status: resolved
type: exploration
parent: conceptql-spec-6sm
created_at: 2026-11-03T17:12:06.831791+00:00
updated_at: 2026-11-03T17:39:18.411963+00:00
resolved_at: 2026-11-03T17:39:18.411957+00:00
resolution: Ryan ruled on 2026-11-03 that the renderer and the move of the spec into conceptql are separate pursuits. The move does not wait for the renderer. The renderer deliberation continues unchanged as conceptql-spec-dcn (child conceptql-spec-dcn.1, questions conceptql-spec-3pr and conceptql-spec-9je). Until it is decided, the spec build draws images with JDE's renderer from a local checkout, as today (see conceptql-spec-6sm.1).
tags:
  - diagram
  - renderer
  - jde
---

Child of the parent seed on moving the spec, operator documentation and diagram rendering into conceptql. Captured 2026-11-03. Open: Ryan has not ruled.

## The problem (review finding 2)

The spec's diagrams come from JDE's renderer: frontend/lib/conceptql-diagram (src/renderer.js 974 lines, src/geometry.js 383 lines) and its static CLI (cli/src/render-static.js 262 lines; jsdom + d3 + resvg). jigsaw-diagram-editor is a PRIVATE repository, and both packages are `"private": true`. conceptql and conceptql_spec are PUBLIC. A public gem's build cannot depend on private code, and conceptql and JDE would depend on each other. conceptql_spec's README already tells public readers to check out JDE (README.cql.md:1555), which they cannot do.

## Options considered

- A. A Ruby static renderer in conceptql, in addition to JDE's JavaScript renderer. REJECTED: two renderers of one picture. JDE seed jde-uo9 (resolved, shipped as epic jigsaw-diagram-editor-cxu3) chose one portable renderer for JDE and the spec. A help diagram that looks different from the editor is a defect.
- B. Move the JavaScript renderer into conceptql as a public package. JDE uses it from there. RECOMMENDED by JDE's session on 2026-11-03. The dependency goes one way (JDE -> conceptql). conceptql's spec build needs Node (the CLI pins Node ^22.22, ^24.15 or >=26). How JDE gets the package is open: files shipped in the gem, an npm package from a git URL, or a published npm package. JDE's Vite build and importmap both need a path to it.
- C. Keep the renderer in JDE and ship only diagram trees. REJECTED: the public spec's images could not be rebuilt from public code.
- D. Go back to graphviz (conceptql's script/spec/grapher.rb). Not pursued: it reverses jde-uo9.
- E. A Ruby renderer as the ONLY renderer, with the browser animating between server-drawn SVGs. Ryan's idea, child seed.

## JDE's answers (session jde, 2026-11-03)

- The D3 renderer survives the possible replacement of Ember. Seed jde-3176 (replace the D3 editor with React Flow or Rete.js) was abandoned on 2026-09-28. Ryan ruled that JDE needs no drag-and-connect editing (seed jde-zrd) and wants the D3 animations kept.
- The Ember replacement is seed jde-3180.1.3 (Rails/Hotwire pages), still open, with spikes only. The diagram spike (branch spike/hotwire-diagram) calls `createRenderer` from conceptql-diagram unchanged, from its Stimulus controllers.
- render-static.js reads two files outside the package: the operator icon sprite (frontend/public/assets/images/operators.svg) and lib/diagram_styles.css. Both must move with any renderer.
- jde-3176.4: JDE's Playwright diagram screenshots are the check that a moved renderer draws the same picture. Screenshots are never updated without Ryan's approval.
- JDE said that option A conflicts with jde-uo9, and that B and C conflict with nothing it knows.

## Assets that become public under B or E

- Roboto (cli/assets/fonts, 3 TTF files): may be public under its license (Apache 2.0 / OFL 1.1). Ship the license text.
- Operator icons (operators.svg): added 2016-02-23 (Dray Lacy) and 2017-02-28 (Matt Schultz). Probably Outcomes Insights work. Ryan decides whether they may be public.
- diagram_styles.css: JDE-authored, compiled from \_vis.sass. It also has non-diagram rules (body, h1, .sidebar), which must be removed first.
