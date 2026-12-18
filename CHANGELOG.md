# Version History

## Known issues

- Missing markdown file rename support from marksman LSP
  - [Github issue](https://github.com/artempyanykh/marksman/issues/153)

## v2.9.7

- fix!(LazyVim): Update to LazyVim 16.0.3 due to flash plugin incompatibility in nvim 0.13
- docs(ruff): Additional comments on ruff line length

## v2.9.6

- feat(extras): add yaml language extras
- feat(extras): add git language extras
- feat(nvim): Sync all LazyVim plugins

## v2.9.5

- feat(nvim): Upgrade to LazyVim v16.0.0

## v2.9.4

- feat(shell): set default terminal shell to fish

## v2.9.3

- fix(solarize): Update to solarized osaka commit SHA f675d9a, fixed diff visibility issues, remove overrides

## v2.9.2

- feat(statix): Install statix from Mason
- feat(solarize): Override colors on matching parentheses
- fix(sqlfluff): Critical fix where sqlfluff would return linting errors for the entire repo for each file opened
- fix(markdownlint-cli2): Critical fix where markdownlint-cli2 does not return errors
- refactor(sqlfluff): Move dialect back into config file
- fix(color): make "transparent = false" so terminal color does not affect background,
  also adjust diff mode colors accordingly

## v2.9.1

- build(nvim): neovim 0.12.1 (from 0.11.x)

## v2.9.0

- feat(lazygit): Add lazygit config file (Unable to override config path in neovim config)
- feat(nix): Add nix language extras
- fix(lazyvim): Upgrade to LazyVim v15.15.0, pinning nvim-treesitter to fix multiple startup issues

## v2.8.0

- feat(mypy): Migrate to config file and add all optional error codes
- feat(ruff): Add ignored rules, allow more args and public methods
- fix(snacks.picker): Make tab navigate instead of select multiple
- feat(LazyVim): Upgrade to lazyvim v15.13.0
- feat(color): Switch to solarized osaka color scheme
- feat(text wrap): Disable text warp
- feat(file list): Use snacks picker and explorer

## v2.7.0

- Add C and cMake lsp support
- Change color scheme to catppuccin due to changes in treesitter
- Ruff set alow-star-arg-any
- Update LazyVim to 15.x
- Update sqlfluff to ignore templating errors
- Add prettier formatter from lazy extras

## v2.6.0

- Control lazy extras from :LazyExtra
- Allow same heading in markdown if
  - Headings are at different nesting levels or
  - Does not share the same parent
- Remove custom window layout for code symbols
- Markdown preview disable auto close

## v2.5.0

- Solved mypy venv issue
- Allow todo author in todo-comments
  - Enabled back TD002

## v2.4.0

- Stacked bufferline
- High resolution dashboard pic
- Ruff link python version
- Add custom remap to paste from yank register
- Linter allow use of assert statements
- Add docker file lsp support

## v2.3.0

- Update sqlfluff configs
- Use 'default' preset for snacks picker (for better vertical notification hist)
- Dynamic win position for trouble symbols
- Add pic to startup dashboard
- bugfix: min width for zen mode width

## v2.2.0

- Replace pylsp with basedpyright
  - More popular and support
  - Better support for code symbols
- Remove nix language support
- Disable lazyvim check order

## v2.1.1

- Ignore docstring return statement check

## v2.1.0

- Force markdown formatter to be always on even if there is no linter errors
- Use CTRL-HJKL to resize windows (CTRL-J only works after zellij version 0.41.2)
  - <https://github.com/zellij-org/zellij/pull/3746>
- Disable dimming in zen mode
- Re-enable animate
- Dynamic layout for grag far (vertical and horizontal monitor)
- set python3 host prog, for dedicated venv for neovim

## v2.0.0

- Revamp LSP setup
  - LSP (for navigation only)
    - Use bare pylsp (disable all linters)
  - Linting
    - Use ruff to replace all linters (enable all rules with preview rules enabled)
  - Static type checker
    - Install mypy separately using strict mode
- Add nix language support (nixfmt formatter not support in Mason yet, need to local install)
- Re-enable lazygit panel jumping via numbers
- Add back borders in blink cmp

## v1.2.0

- Config lazygit
  - No ff for merging
  - Customize git log
  - Dynamic vertical and horizontal layout
- Migrating to LazyVim v14
  - Dynamic vertical and horizontal layout for new snacks terminal
  - Dynamic vertical and horizontal layout for fzf (replaced telescope)
  - Tab selection for fzf
  - Config zen mode width
  - Removed border configs
  - Customize keybinds for blink auto completion

## v1.1.0

- Config linters
  - set max line length of markdownlint-cli-2 to 120
  - set max line length of sqlfluff to 120

## v1.0.0

- Lazy extras
  - Language support
    - python
    - markdown
    - json
    - toml
    - sql
  - Coding
    - mini surround
  - Editor
    - telescope
    - Super Tab
      - Use tab for auto completion
  - UI
    - treesitter context
- LSP
  - Show server sources for LSP errors
  - Configure pylsp
    - line length
    - Use flake8, pydocstyle (google), pylint, rope_completion
    - Add mypy and rope
  - Disable inlay hints
- UI
  - Add boarder to all floating windows
    - lspconfig diagnostics
    - auto completetion
    - Mason
    - Noice
    - lspconfig
  - Dynamic layout strategy for telescope
  - Add color column at 120 char
  - Add fold signs
- Editor
  - Disable autowrite
  - Add spell check for all file types
