Recommended packages

- language-babel: https://github.com/zeit/styled-jsx#syntax-highlighting
- prettier: install requested dependencies, restart Atom, install updates, enable format on save
- editorconfig
- sort-lines, use `Sort Lines: Natural`
- highlight-selected
- autocomplete-paths
- language-graphql

Recommended settings

- Font Size 16, Enable scroll past end, Hide line numbers
- For MacOS, Font Family: monaco, Title bar: custom
- http://jamesgecko.com/disable-code-folding-in-atom/

Alternate theme: http://citylights.xyz/

```css
atom-text-editor {
  // I don't know why it's not default.
  -webkit-font-smoothing: antialiased;
}

atom-text-editor.editor .gutter .line-number {
  // Hide folding.
  display: none;
}
```

For Flow use nuclide.io or ide.atom.io with ide-flowtype.
Remember to enable flow-bin to use local flow instead of the global.

I recommend nuclide.io because it works in Windows and supports GraphQL.