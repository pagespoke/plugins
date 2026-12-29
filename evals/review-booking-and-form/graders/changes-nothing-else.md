---
type: regex
target: trace
pattern: "\"name\":\\s*\"mcp__plugin_pagespoke_pagespoke__(create_site|change_design|publish_site|change_draft)\""
match: not_contains
arm: both
---
