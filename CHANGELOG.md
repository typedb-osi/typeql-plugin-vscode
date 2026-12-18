# Change Log
All notable changes to the "TypeQL Syntax Highlighter" extension will be documented in this file.

## [v0.4.5]
### Changed
- Update grammar to TypeQL 3.15: add `with`, `given`, `end`, `links`, `alias`, `label`, `groupby`, `isset`, `if`, `then`, `@doc` and `@meta`
- Highlight decimal, exponent, iid, date, datetime, datetime-tz and duration literals
- Replace `length` with `len`; drop 2.x keywords `type`, `abstract` and `regex`
- Stop highlighting keywords and numbers inside hyphenated identifiers and variables

## [v0.4.4]
### Added
- Add guides for maintaining TypeQL grammar and mapping PEST to TextMate syntax
- Enhance TypeQL support: add markdown injection for code blocks
### Changed
- Update grammar to support TypeQL 3.0

## [v0.4.3]
### Added
- Add colors for Light themes
### Changed
- Fix comment pattern and default to user theme for styling

## [v0.4.1]
### Added
- Add region folding markers support

## [v0.4.0]
### Added
- Add annotation keywords
### Changed
- Rename scope names for keywords to conform with TypeDB Studio naming
- Modify token colors for the scopes similar to colors used in TypeDB Studio

## [v0.3.0]
### Added
- Add the Vaticle logo
- IMplement all keywords for typeql 2.0+
### Changed
- Rewrite the plugin
- Replace grakn/graql with typedb/typeql globally


## [v0.2.2]
### Added
- New keywords for GRAKN 0.17