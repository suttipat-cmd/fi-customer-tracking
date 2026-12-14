# FI Customer Tracking UI conventions

Use the shared components in `style.css` and the existing rendering helpers in
`script.js` when adding or changing pages. Preserve the pixel treatment and use
the theme variables rather than hard-coded accent colours.

- Use `pageHeader()` for page headings and breadcrumbs.
- Use `.panel`, `.panel-header` and `.panel-body` for grouped content; use
  `.panel-footer-actions` for form actions and `.toolbar` for filters.
- Use `.btn` with a semantic variant (`.btn-primary`, `.btn-secondary`,
  `.btn-danger` or `.btn-success`); use `.btn-small` for secondary compact
  actions. Preserve accessible labels for icon-only controls.
- Use `.form-grid`, existing field labels and `.required` for forms. Required
  markers have a semantic colour independent of the selected theme.
- Use `.dialog-header`, `.dialog-body` and `.dialog-actions` for dialogs, and
  `.table-wrap` or `.ag-grid-shell` for scrollable tables.
- The compact spacing scale is `--ui-space-1` through `--ui-space-6` (4 to
  24 px), with shared control and panel sizes. At mobile widths use the shared
  responsive rules; do not shrink primary touch actions below 44 px.
- Check light and dark modes, long Thai text, focus states, desktop and mobile
  widths whenever changing a shared component. Do not change data, permissions
  or submit behaviour as part of visual-only work.

## Seasonal presentation

The optional Pixel Christmas Office layer lives in `christmas.css` and uses
`data-christmas` on the root. The default is active from 1 December through
5 January in Bangkok time. The header selector offers automatic/on/off; an
explicit choice is saved in that browser's local storage, while automatic
removes the override. It does not alter user profiles or database
data. Existing accent colours and semantic status colours remain in use.
Decorations are non-interactive and the existing loader respects reduced motion.
