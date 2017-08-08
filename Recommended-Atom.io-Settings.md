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
atom-text-editor {
  /* some themes need 1em padding-left to the scroll-view */
  /* padding-left: 1em; */
  /* improve font look for non retina displays in macOS */
  -webkit-font-smoothing: antialiased;
}
```

Nuclide Settings

- Enable flow-bin to use local flow instead of the global
- set Nuclide-file-tree

Tips

- type `log` then press tab. Yes, no more typing console.log
- use https://nuclide.io/docs/quick-start/getting-started for the React Native development