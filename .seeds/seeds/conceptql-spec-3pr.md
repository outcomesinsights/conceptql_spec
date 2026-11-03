---
id: conceptql-spec-3pr
title: "Which renderer: move JDE's JavaScript renderer into conceptql as a public package (JDE's recommendation), or make one Ruby renderer in conceptql draw every diagram, with the browser animating between server-drawn SVGs (Ryan's idea, seed conceptql-spec-dcn.1)? The Ruby idea needs JDE's view and two experiments first."
status: captured
type: question
created_at: 2026-11-03T17:12:16.827613+00:00
updated_at: 2026-11-03T18:54:51.709866+00:00
relationships:
  - target_id: conceptql-spec-dcn
    rel_type: questions
    created_at: 2026-11-03T17:38:23.883839+00:00
---

2026-11-03: JDE's session now supports the Ruby renderer (conceptql-spec-dcn.1, section "JDE's view"; JDE seed jde-14w). It says the server-drawn SVG fits its Hotwire direction and adds no new wait. It did not say whether its earlier recommendation (move the JavaScript renderer) still stands. Experiment 1 (port and compare 70 statements) is unopposed. Experiment 2 belongs in JDE. Not ruled.
