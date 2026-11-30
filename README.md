# LynxOffice Homebrew Tap

LynxOffice offers two Homebrew formulae for macOS. The `lynxoffice-mcp` formula installs the MCP server for AI agents, and the `lynxoffice` formula installs the command-line tool for Terminal and scripts. Both formulae require macOS 14 or later and support Apple silicon and Intel.

## Install

~~~bash
# MCP server for compatible AI clients
brew install lynxoffice/tap/lynxoffice-mcp

# Command-line tool for Terminal and scripts
brew install lynxoffice/tap/lynxoffice
~~~

| Formula | How to get started | Downloads and checksums |
| --- | --- | --- |
| `lynxoffice-mcp` | [MCP client setup](https://lynxoffice.com/mcp/#install) | [MCP releases](https://github.com/LynxOffice/lynxoffice-mcp-mac/releases) |
| `lynxoffice` | Run `lynxoffice help` or open the [CLI guide](https://lynxoffice.com/cli/#commands). | [CLI releases](https://github.com/LynxOffice/lynxoffice-cli-mac/releases) |

To update an installed tool, run `brew upgrade lynxoffice-mcp` or `brew upgrade lynxoffice`.

The repository is named `homebrew-tap` because Homebrew requires a tap’s repository name to start with `homebrew-`.

---

© 2009–2026 Kdan Mobile Software Ltd. All Rights Reserved.
