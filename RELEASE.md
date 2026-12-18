# Release process
- update `version` in `package.json` and describe changes in `CHANGELOG.md`
- install `vsce`: install [Node.js](https://nodejs.org/en) and run `npm install -g @vscode/vsce` ([Visual Studio Code guide](https://code.visualstudio.com/api/working-with-extensions/publishing-extension#vsce))
- run `vsce package` inside the repo's root directory 
- go to the [publishers list](https://marketplace.visualstudio.com/manage/publishers/typedb), press `...` near `TypeQL` and upload the generated `.vsix` file via `Update`.
- upload the same `.vsix` to [Open VSX](https://open-vsx.org/extension/typedb/typeql) via the publish button on open-vsx.org, or run `npx ovsx publish <file>.vsix -p <token>` with a token from your [Open VSX settings](https://open-vsx.org/user-settings/tokens)
- after pushing, create a GitHub release tagged with the version, with the `CHANGELOG.md` entry as notes and the `.vsix` attached: `gh release create <version> <file>.vsix --target master --title "<version>" --notes "<changelog entry>"`
