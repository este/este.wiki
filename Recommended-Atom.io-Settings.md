Recommended packages:

- language-babel
  - https://github.com/zeit/styled-jsx#syntax-highlighting
- language-graphql
- nuclide
  - Nuclide-file-tree; disable Show open files and Show uncommited changes
  - Nuclide-flow; enable Use the Flow binary...
  - Enable 'Automatically show and hide diagnostics panel' in diagnostics panel
- prettier-atom
  - Install (linter) dependency? Never.
  - Enable Format on Save
- editorconfig
- highlight-selected
- sort-lines (for OCD people)

Recommended settings:

- Core
  - for macOS, set Title bar to custom 
- Editor
  - set Font Size 18, enable Scroll Past End, disable Show Line Numbers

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

// disable highlight focused line
.editor.is-focused {
  .line.cursor-line {
    background: transparent;
  }
}
```

As for ide.atom.io with ide-flowtype, it's fine, but does not work with Windows and does not support GraphQL.

If something does not work, then https://discuss.atom.io/t/how-to-completely-uninstall-atom-for-mac/9084/16 and install it again.

And don't forget to install Chrome react-developer-tools and Relay DevTools.