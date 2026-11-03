---
id: conceptql-spec-6sm.4.1
title: 'Wild hair: one Ruby renderer draws every diagram on the server, and the browser animates between the old and new SVG'
status: resolved
type: idea
parent: conceptql-spec-6sm.4
created_at: 2026-11-03T17:12:16.429246+00:00
updated_at: 2026-11-03T17:39:17.972209+00:00
resolved_at: 2026-11-03T17:39:17.972200+00:00
resolution: 'Split out on 2026-11-03 with the renderer question: continued unchanged as conceptql-spec-dcn.1, under the separate renderer pursuit conceptql-spec-dcn. Not decided here.'
tags:
  - diagram
  - renderer
  - jde
  - hotwire
---

Child of the seed on diagram rendering. Captured 2026-11-03. Ryan's idea, which he called a "wild hair". Not yet put to JDE's session. Not ruled.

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
