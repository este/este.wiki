Extensions:

- Prettier - Code formatter
- Editorconfig
- TSLint

Settings:

```json
{
  "workbench.startupEditor": "newUntitledFile",
  "workbench.statusBar.feedback.visible": false,
  "editor.fontSize": 20,
  "editor.lineNumbers": "off",
  "editor.renderIndentGuides": false,
  "workbench.fontAliasing": "antialiased",
  "editor.minimap.enabled": false,
  "editor.renderLineHighlight": "none",
  "editor.folding": false,
  "workbench.editor.showIcons": false,
  "explorer.openEditors.visible": 0,
  "editor.tabSize": 2,
  "explorer.confirmDragAndDrop": false,
  "editor.formatOnSave": true,
  "explorer.confirmDelete": false,
  "workbench.activityBar.visible": false,
  "workbench.iconTheme": null,
  "editor.occurrencesHighlight": false,
  "editor.matchBrackets": false,
  "workbench.statusBar.visible": false,
  "window.zoomLevel": 0,
  "editor.hideCursorInOverviewRuler": true,
  "git.enabled": false
}
```

DEPRECATED:

I still prefer Atom because with Nuclide it has better Flow support. It shows `[1]: components/Foo.js:34`.
Maybe, I will switch to VSCode after switch to ReasonML.

Install: 

- Babel JavaScript
- Editor Config
- Flow Language Support
- Prettier
- Graphql For VSCode

Disable built-in JavaScript and TypeScript extensions (https://code.visualstudio.com/updates/v1_21#_extensions) to show Flow hints only.

```json
{
  "editor.folding": false,
  "editor.fontSize": 18,
  "editor.formatOnSave": true,
  "editor.hideCursorInOverviewRuler": true,
  "editor.lineNumbers": "off",
  "editor.matchBrackets": false,
  "editor.minimap.enabled": false,
  "editor.occurrencesHighlight": false,
  "editor.overviewRulerBorder": false,
  "editor.renderIndentGuides": false,
  "editor.renderLineHighlight": "none",
  "editor.tabSize": 2,
  "explorer.openEditors.visible": 0,
  "flow.useNPMPackagedFlow": true,
  "javascript.validate.enable": false,
  "scm.diffDecorations": "none",
  "typescript.validate.enable": false,
  "window.zoomLevel": 0,
  "workbench.activityBar.visible": false,
  "workbench.editor.showIcons": false,
  "workbench.fontAliasing": "antialiased",
  "workbench.iconTheme": null,
  "workbench.statusBar.visible": false,
}
```