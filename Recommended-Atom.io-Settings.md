Recommended packages

- language-babel; https://github.com/zeit/styled-jsx#syntax-highlighting
- prettier; install requested dependencies, restart Atom, install updates, enable Format Filen on Save, exclude package.json (because it wrap lines)
- editorconfig
- nuclide; Nuclide-flow - enable Use the Flow binary, Nuclide-file-tree - disable Show open files and Show uncommited changes
- highlight-selected
- autocomplete-paths
- language-graphql

Recommended settings

- Core; for macOS, set Title bar to custom 
- Editor; set Font Size 18, enable Scroll Past End, disable Show Line Numbers

Alternate theme: http://citylights.xyz/

```css
atom-text-editor {
  // I don't know why it's not default.
  -webkit-font-smoothing: antialiased;
}

atom-text-editor.editor .gutter .line-number .icon-right {
  // https://jamesgecko.com/disable-code-folding-in-atom/
  display: none;
}
```

As for ide.atom.io with ide-flowtype, it's fine, but does not work with Windows and does not support GraphQL.
