---
id: conceptql-spec-74c
title: Do operator examples travel in the metadata that JDE embeds in every page (boot_config_helper.rb:12), or through a separate file and ConceptQL method that JDE reads only for help?
status: resolved
type: question
created_at: 2026-11-03T17:12:17.672149+00:00
updated_at: 2026-11-03T17:39:30.271590+00:00
resolved_at: 2026-11-03T17:39:30.271579+00:00
relationships:
  - target_id: conceptql-spec-6sm.3
    rel_type: questions
    created_at: 2026-11-03T17:12:17.673880+00:00
---

RULED 2026-11-03 (Ryan), and the question was framed wrongly. The operator code is the source of all operator metadata, examples included: an example's title and statement are defined in the operator class and appear in ConceptQL.metadata because they come from the code. Results and diagram data are NOT stored in code. The spec build generates them as artifacts and stores them at predictable paths, so that the API, MCP and the editor's documentation can read them easily. Whether the editor puts examples into the metadata that every page carries is the editor's own choice.
