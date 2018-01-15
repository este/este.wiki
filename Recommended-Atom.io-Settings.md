Recommended packages

- language-babel; https://github.com/zeit/styled-jsx#syntax-highlighting
- prettier; install requested dependencies, restart Atom, install updates, enable format on save
- editorconfig
- nuclide; enable Nuclide-flow / Use the Flow binary..., TODO: Zrusit ty sracky.
- highlight-selected
- autocomplete-paths
- language-graphql, proc? nuclide to ma

Recommended settings

- Core; set Title bar: custom for macOS 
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

As for ide.atom.io with ide-flowtype; It's fine, but does not work in Windows and does not support GraphQL.
