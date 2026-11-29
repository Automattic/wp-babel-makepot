# wp-babel-makepot

Tools for extracting translatable strings from JavaScript into POT files for WordPress:

- [`@automattic/wp-babel-makepot`](packages/wp-babel-makepot): a CLI that compiles source files with Babel and writes the strings it finds to POT files.
- [`@automattic/babel-plugin-i18n-calypso`](packages/babel-plugin-i18n-calypso): the Babel plugin it uses, which collects `translate()`, `__()` and related calls.

Both were developed in [wp-calypso](https://github.com/Automattic/wp-calypso) until November 2026 and moved here with their history. Calypso now extracts strings with `wp-oxc-makepot`.

## Develop

```
npm install
npm test
```
