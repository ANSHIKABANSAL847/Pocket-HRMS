# shared-ui: runtime shared UI

These files are **not compiled into any app**. The shell reads them from disk on
every request and serves them:

| File | Served at | What it controls |
|---|---|---|
| `config.json` | used by `/ui/frame` | brand, sidebar menu (and which roles see each item), zone colours |
| `header.html` | `/ui/frame` | top bar |
| `sidebar.html` | `/ui/frame` | left menu |
| `footer.html` | `/ui/frame` | "Served by" badge |
| `styles.css` | `/ui/styles.css` | all CSS |

Edit a file, save it and refresh the browser. Every app (shell, attendance,
payroll, onboarding) shows the change. No rebuild, no restart.

Templates use a small subset of Mustache:
`{{name}}` (HTML-escaped value), `{{a.b}}` (nested value),
`{{#list}}...{{/list}}` (loop, or "if true"), `{{^x}}...{{/x}}` ("if empty or false"),
`{{.}}` (current item of a list of strings).

In production, put this folder on S3, a CDN or a database and point
`SHARED_UI_DIR` (or the reader in `apps/shell/lib/shared-ui.ts`) at it.
