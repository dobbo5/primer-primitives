---
id: every-scheme
severity: error
check:
  kind: every-mode
  axis: colorScheme
  tokens:
    roles: [background, text]
---

# Every color is decided for light and dark

Each `bgColor` and `fgColor` token has a value chosen for dark, by an override or through the base
color it aliases. A dark value that falls back to the light one is a forgotten decision.
