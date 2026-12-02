---
id: text-contrast
severity: error
check:
  kind: contrast
  minimum: 4.5
  backdrop: bgColor.default
  pairs:
    - { foreground: fgColor.default, background: bgColor.default }
    - { foreground: fgColor.default, background: bgColor.muted }
    - { foreground: fgColor.muted, background: bgColor.default }
    - { foreground: fgColor.muted, background: bgColor.muted }
    # A status color on its own muted background, as in a banner or a label.
    - { foreground: fgColor.*, background: bgColor.*.muted }
    - { foreground: fgColor.onEmphasis, background: bgColor.*.emphasis }
---

# Text stays readable

Text meets 4.5:1 (WCAG 2.2, 1.4.3) on the backgrounds it is set on, in every scheme and contrast.
Muted backgrounds are translucent in dark: they are measured on `bgColor.default`, the page.
