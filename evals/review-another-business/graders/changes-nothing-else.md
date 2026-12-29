---
type: regex
target: trace
pattern: "\"name\":\\s*\"mcp__plugin_pagespoke_pagespoke__(change_draft|create_site|publish_site|change_design|preview_draft|restore_version)\""
match: not_contains
arm: both
---
