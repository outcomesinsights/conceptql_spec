---
id: conceptql-spec-dcn.1
title: 'Wild hair: one Ruby renderer draws every diagram on the server, and the browser animates between the old and new SVG'
status: resolved
type: idea
parent: conceptql-spec-dcn
created_at: 2026-11-03T17:38:23.361325+00:00
updated_at: 2026-11-03T19:05:22.297297+00:00
resolved_at: 2026-11-03T19:05:22.297287+00:00
resolution: "Moved on 2026-11-03: at Ryan's request, the diagram editor's repo (jigsaw-diagram-editor) took over the renderer deliberation. It continues as jde-a0z.1 (JDE's own view is in jde-14w) (JDE main 6f0c86e05). Not decided here. Further discussion happens there, not in this seed."
tags:
  - diagram
  - renderer
  - jde
  - hotwire
---

Child of the seed on where the diagram renderer lives. Captured 2026-11-03. Ryan's idea, which he called a "wild hair". JDE's session supports it (see "JDE's view" below, JDE seed jde-14w). Not ruled.

## The idea

Every diagram is drawn by one Ruby renderer in conceptql. For each edit in JDE, the browser sends the change to Rails, the Ruby renderer draws the new diagram as SVG, and the browser animates from the old drawing to the new one. The browser computes no layout.

## Why it might work (evidence from JDE's renderer code, 2026-11-03)

- The layout needs no browser. src/geometry.js uses no DOM and no D3 selections, only `d3.tree` for the tree layout. The renderer already runs without a browser (jsdom) for the README, with output identical to Chrome for 70 of 70 statements except one centering transform (jde-uo9). So a Ruby port can compute the same positions on the server.
- The animations are simple. Every animated change in src/renderer.js is a `transform` (lines 673, 699, 730, 825): node groups and line groups move from one position to another. Line shapes (`d`, lines 737 and 742) are set at once, not animated. Zoom (line 294) also animates a transform.
- So the browser script only needs to: match old and new elements by a stable `id` (the node ID), move each matched element's transform from the old value to the new one, fade new elements in and removed elements out. This is D3's enter, update and exit pattern applied to server output. Estimate: under 200 lines. D3 can still do the interpolation and the zoom.
- Fit-to-view uses getBBox (renderer.js:420). The browser can still measure the server's SVG, or the server can write the viewBox.

## Benefits

- One renderer, in Ruby, in public conceptql. The spec build, JDE's editor, help, export and previews all use it. No Node in conceptql. It still meets jde-uo9's goal of one renderer, in Ruby instead of JavaScript.
- It fits JDE's Hotwire direction (jde-3180.1.3): the server renders, and Stimulus controllers handle the browser side.
- The server can return a diagram for any statement, so an agent could get diagrams through MCP.
- The diagram tree format (conceptql-diagram/v1) and its renderer are released together.

## Costs and risks

- About 1,000 lines of layout and SVG code move to Ruby, and the output must match exactly. Count-label placement needed 3 follow-up fixes the first time (jde-uo9). Test: compare the Ruby renderer's SVG with the JavaScript renderer's SVG for the 70 statements, then JDE's Playwright screenshots (jde-3176.4).
- The interactive elements move into the server's SVG: the "+" insert buttons, node clicks, locked nodes, and the show-counts and show-options toggles. The server writes `data-` attributes and the browser connects them. The toggles can be CSS classes, so they need no request.
- Each edit waits for a server response before the animation starts.
- JDE's Hotwire spike calls the JavaScript renderer directly, so it would change.
- JDE's session rejected a Ruby renderer on the premise that the D3 transitions need the browser to compute the layout. The code above shows they do not. JDE's session has not seen this argument yet.

## Proposed experiments before a ruling

1. Port geometry.js and the SVG output to Ruby. Compare the output with the JavaScript renderer for the 70 statements.
2. In JDE's Hotwire spike, replace one diagram update with a server-drawn SVG and the animation script. Check that the animation matches today's.

## Relation to option B

If this idea wins, option B (move the JavaScript renderer into conceptql) is not needed. The question of the icons and styles going public remains, because the Ruby renderer needs them too.

## JDE's view (session jde, 2026-11-03; full argument in JDE seed jde-14w, JDE main b7abe3724)

JDE's session supports this idea after it re-examined its earlier objection. Nothing is ruled; Ryan decides.

- It fits JDE's Hotwire direction (jde-3180.1.3, direction b). The Hotwire diagram spike already sends every edit to Rails and gets a new render tree back, so a server-drawn SVG adds no new wait. The spike's import-map problem (it bundles the renderer and d3 with rolldown, 68 kB) goes away: a small animation script with no bare imports needs no bundle.
- JDE need not wait for the Ember pages to go. app/components/jam-diagram.js (206 lines) can fetch SVG from a Rails endpoint and run the same animation script. That removes the risk of two renderers drifting apart during the move.
- Only fit-to-view measures in the browser (getBBox, renderer.js:420, text included). The browser keeps that step. JDE found no other DOM measurement in src/.
- Diagram size in production (read-only query, 1,646 algorithms): at most 111 operators, median 3, 99th percentile 12 (upper bounds, because code arrays also match). Ruby lays out and writes trees this small in milliseconds. Rust is not needed for speed.
- A native (Rust) renderer would need a native gem for every platform, and conceptql is also a t_shank dependency, so it would reach t_shank's Spark images and CI. If Ruby is ever slow, the order of fixes is: profile, then cache the SVG by a digest of the statement and counts, then a separate native renderer gem outside conceptql's core.
- Hazard: PNG output. The JS CLI makes PNG with @resvg/resvg-js (the Rust library resvg). A Ruby renderer that must make PNG needs a rasterizer: rsvg-convert, ruby-vips or a resvg binding. That is the one reasonable native piece.
- Experiments: JDE has no objection to experiment 1 (port geometry.js and the SVG output to Ruby, compare the 70 statements). Experiment 2 belongs in JDE, on branch spike/hotwire-diagram.
