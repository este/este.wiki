Recommended packages

- prettier, enable format on save, single quotes, trailing comma all
- editorconfig
- sort-lines, use `Sort Lines: Natural`
- language-babel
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
// Hide weird current line boxes.
atom-text-editor.editor .gutter .line-number {
  display: none;
}
```

https://ide.atom.io settings

- Enable flow-bin to use local flow instead of the global

Tips

- type `log` then press tab. Yep, no more typing console.log