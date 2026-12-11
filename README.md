# homebrew-nook

Homebrew tap for [Nook](https://github.com/kasfulk/nook), a database workbench
for SQLite, PostgreSQL, and MySQL.

```sh
brew install kasfulk/nook/nook
```

Installs two binaries: `nook` (desktop app) and `nook-cli` (CLI and MCP server).

The macOS archives are not codesigned. If Gatekeeper quarantines them:

```sh
xattr -d com.apple.quarantine "$(brew --prefix)/bin/nook"
xattr -d com.apple.quarantine "$(brew --prefix)/bin/nook-cli"
```

## Updating the formula

`Formula/nook.rb` is rendered from
[`packaging/homebrew/nook.rb.template`](https://github.com/kasfulk/nook/blob/main/packaging/homebrew/nook.rb.template)
and published as a release asset named `nook.rb`. On each Nook release:

```sh
curl -fsSL https://github.com/kasfulk/nook/releases/latest/download/nook.rb \
  -o Formula/nook.rb
git add Formula/nook.rb
git commit -m "nook $(sed -n 's/^  version "\(.*\)"/\1/p' Formula/nook.rb)"
git push
```
