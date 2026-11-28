# Changelog

This is the changelog of `better-gdscript-syntax`. Releases and their respective
changes are listed here. The order of releases is time and **not** version based!
For a list of all available releases see the
[tags section on Github](https://github.com/Cielquan/krys-colors/tags).

<!-- Valid subcategories
NOTE: please use them in this order.
### BREAKING CHANGES
### New features
### Bugfixes
### Documentation
### Miscellaneous
-->

## [Unreleased]

[diff better-gdscript-syntax/v1.0.2...main](https://github.com/Cielquan/krys-colors/compare/better-gdscript-syntax/v1.0.2...main)

## better-gdscript-syntax/v1.0.2 (2026-11-28)

[diff better-gdscript-syntax/v1.0.1...better-gdscript-syntax/v1.0.2](https://github.com/Cielquan/krys-colors/compare/better-gdscript-syntax/v1.0.1...better-gdscript-syntax/v1.0.2)

### Bugfixes

- Fix integers containing `_` being erroneously flagged as invalid
- Fix inline arrays in for loops being erroneously matched as type annotations

## better-gdscript-syntax/v1.0.1 (2026-10-17)

[diff better-gdscript-syntax/v1.0.0...better-gdscript-syntax/v1.0.1](https://github.com/Cielquan/krys-colors/compare/better-gdscript-syntax/v1.0.0...better-gdscript-syntax/v1.0.1)

### Bugfixes

- Fix scope for colon after func declarations (punctuation.definition -> punctuation.section)
- Fix words being cut in two after an accessor dot, when the word starts with a upper case letter

## better-gdscript-syntax/v1.0.0 (2026-09-28)

[diff 20daec7...better-gdscript-syntax/v1.0.0](https://github.com/Cielquan/krys-colors/compare/better-gdscript-syntax/20daec7...better-gdscript-syntax/v1.0.0)

- Initial release
