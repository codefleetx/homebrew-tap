# codefleetx/tap

Homebrew tap for **[Thinketh](https://github.com/codefleetx/thinketh-releases)**:
the progress pulse for you and your AI agents.

```bash
brew install codefleetx/tap/thinketh
thinketh up                                 # start the server and open the dashboard
```

[![Agents connect over MCP, the CLI or the REST API to one local Thinketh server](https://raw.githubusercontent.com/codefleetx/thinketh-releases/main/assets/how-it-works.svg)](https://github.com/codefleetx/thinketh-releases)

| Task | Command |
|---|---|
| Upgrade | `brew update && brew upgrade thinketh` |
| Check the version | `thinketh version` |
| Uninstall | `brew uninstall thinketh` (your data stays in `~/.thinketh`) |

Homebrew asks once whether to trust this tap; answer `y`.
Not on a Mac? Use `npm install -g thinketh` or a binary from the
[releases page](https://github.com/codefleetx/thinketh-releases/releases).

Casks in this repository are written by the Thinketh release pipeline; do not
edit them by hand. Thinketh is proprietary software, free to use.
Copyright (c) 2026 Chandrashekhar Bhosale. All rights reserved.
