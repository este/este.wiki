Extensions:

- Prettier
- ESLint. Add to settings
```
"eslint.validate": [
    { "language": "typescript", "autoFix": true },
    { "language": "typescriptreact", "autoFix": true }
  ],
```
- Todo Tree
- Clipboard History
- GraphQL (Prisma)

Some useful keyboard shortcuts:

- rename: f2
- peek references: shift f12
- refactor: shift ctrl r
- find symbol: cmd t
- delete right: ctrl j
- toggle panel: cmd j
- breadcrumbs (AST code navigation): cmd shift .


Settings:

```json
{
  "editor.folding": false,
  "editor.fontSize": 20,
  "editor.formatOnSave": true,
  "editor.hideCursorInOverviewRuler": true,
  "editor.lineNumbers": "off",
  "editor.matchBrackets": false,
  "editor.minimap.enabled": false,
  "editor.occurrencesHighlight": false,
  "editor.renderIndentGuides": false,
  "editor.renderLineHighlight": "none",
  "editor.tabSize": 2,
  "explorer.autoReveal": false,
  "explorer.confirmDelete": false,
  "explorer.confirmDragAndDrop": false,
  "explorer.openEditors.visible": 0,
  "git.enabled": false,
  "typescript.updateImportsOnFileMove.enabled": "always",
  "window.zoomLevel": 0,
  "workbench.activityBar.visible": false,
  "workbench.editor.showIcons": false,
  "workbench.iconTheme": null,
  "workbench.startupEditor": "newUntitledFile",
  "workbench.statusBar.feedback.visible": false,
  "emmet.showExpandedAbbreviation": "never",
  "workbench.colorTheme": "Kimbie Dark",
  "breadcrumbs.enabled": true
}
```

Keyboard Shortcuts

- cmd 1, cmd 2 for tab switching aka openEditorAtIndex
- redo to cmd y
