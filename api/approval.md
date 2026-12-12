# Approval

Quoriverse never releases content without your OK. A run stops at its approval point with the status `awaiting_approval`.

1. Read the result: `GET /runs/{id}/result`.
2. Decide: `POST /runs/{id}/decision` with `{"decision":"approve"}` or `{"decision":"reject","comment":"..."}`.
   Optional `edits` change texts (posts, hashtags, alt texts, ...) in the same shape as the portal's approval edits.
3. After approval download everything with `GET /runs/{id}/export` (ZIP with texts and images).
   Before approval the export answers `409 not_approved`.

A rejected run ends with the status `rejected`; unused reserved credit is released, see [Credits](credits.md).

Find earlier results again with `GET /contents` (filters: `brandId`, `workflow`, `channel`, `status`, `q`) or the MCP tool `list_contents`. Content you delete in the portal moves to the trash for 30 days and is no longer listed.
