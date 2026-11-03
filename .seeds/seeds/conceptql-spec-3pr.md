---
id: conceptql-spec-3pr
title: "Which renderer: move JDE's JavaScript renderer into conceptql as a public package (JDE's recommendation), or make one Ruby renderer in conceptql draw every diagram, with the browser animating between server-drawn SVGs (Ryan's idea, seed conceptql-spec-dcn.1)? The Ruby idea needs JDE's view and two experiments first."
status: captured
type: question
created_at: 2026-11-03T17:12:16.827613+00:00
updated_at: 2026-11-03T18:55:42.502486+00:00
relationships:
  - target_id: conceptql-spec-dcn
    rel_type: questions
    created_at: 2026-11-03T17:38:23.883839+00:00
---

2026-11-03: JDE's session now supports the Ruby renderer (conceptql-spec-dcn.1, section "JDE's view"; JDE seed jde-14w). It says the server-drawn SVG fits its Hotwire direction and adds no new wait. Later the same day, JDE's session withdrew its earlier recommendation (move the JavaScript renderer into conceptql as a public package), because that recommendation assumed the D3 animations need the browser to compute the layout, which conceptql-spec-dcn.1 shows is false. JDE now recommends the Ruby renderer. The JavaScript package stays the fallback if experiment 1 cannot match the JavaScript renderer's output for the 70 statements. JDE takes no position on where the renderer seeds go (conceptql question conceptql-3i7). Recorded in jde-14w (JDE main 062ec9375). Experiment 1 (port and compare 70 statements) is unopposed. Experiment 2 belongs in JDE. Not ruled.
