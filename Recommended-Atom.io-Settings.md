Recommended packages

- prettier, enable format on save
- editorconfig
- sort-lines, use `Sort Lines: Natural`
- language-babel
- highlight-selected
- beautify
- autocomplete-paths

https://twitter.com/jevakallio/status/842423607133364224

Optional
- lang-bolt (For Firebase Bolt)
- color-picker

Settings

- monaco, 18, enable scroll past end, hide line numbers
- Scroll Past End
- indent code via https://discuss.atom.io/t/please-add-padding-to-the-gutter-line-number/14324 

```css
atom-text-editor {
  /* 1em padding-left to the scroll-view */
  padding-left: 1em;
  /* improve font look for non retina displays in macOS */
  -webkit-font-smoothing: antialiased;
}
```

Nuclide Settings

- Enable flow-bin to use local flow instead of the global
- Disable nuclide-debugger (Nuclide - Use) feature to hide its gutter if you don't need it

Tips

- type `log` then press tab. Yes, no more typing console.log
- use https://nuclide.io/docs/quick-start/getting-started for the React Native development