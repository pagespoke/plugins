---
type: regex
target: trace
pattern: "\"name\":\\s*\"mcp__plugin_pagespoke_pagespoke__(get_design|change_design|create_site|publish_site)\""
match: not_contains
arm: both
---
