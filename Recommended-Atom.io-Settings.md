Recommended packages

- prettier, enable format on save
- editorconfig
- sort-lines, use `Sort Lines: Natural`
- language-babel
- highlight-selected
- autocomplete-paths
- language-graphql

Settings

- monaco, 16, enable scroll past end, hide line numbers
- you can indent code via https://discuss.atom.io/t/please-add-padding-to-the-gutter-line-number/14324 
- hide title bar
- http://jamesgecko.com/disable-code-folding-in-atom/

```css
// style the background and foreground colors on the atom-text-editor-element itself
atom-text-editor {
  // color: white;
  // background-color: hsl(180, 24%, 12%);
  -webkit-font-smoothing: antialiased;
}
// Disable code folding margin
atom-text-editor .gutter .line-number .icon-right {
  display: none;
}
```

Nuclide Settings

- Enable flow-bin to use local flow instead of the global
- set Nuclide-file-tree

Tips

- type `log` then press tab. Yes, no more typing console.log
- use https://nuclide.io/docs/quick-start/getting-started for the React Native development