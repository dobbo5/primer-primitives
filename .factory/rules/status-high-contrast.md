---
id: status-high-contrast
severity: warning
check:
  kind: every-mode
  axis: contrast
  tokens:
    names:
      - fgColor.accent
      - fgColor.success
      - fgColor.attention
      - fgColor.severe
      - fgColor.danger
      - fgColor.done
      - fgColor.sponsors
---

# Status text is decided for high contrast

High contrast is a theme people choose because they need it. Each status text color has its own
high-contrast value in light and in dark, rather than the default one carried over.
