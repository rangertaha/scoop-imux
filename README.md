# scoop-imux

[![Tests](https://github.com/rangertaha/scoop-imux/actions/workflows/ci.yml/badge.svg)](https://github.com/rangertaha/scoop-imux/actions/workflows/ci.yml) [![Excavator](https://github.com/rangertaha/scoop-imux/actions/workflows/excavator.yml/badge.svg)](https://github.com/rangertaha/scoop-imux/actions/workflows/excavator.yml)

[Scoop](https://scoop.sh) bucket for [imux](https://github.com/rangertaha/imux),
an i3-style tiling terminal multiplexer.

## Installation

```pwsh
scoop bucket add imux https://github.com/rangertaha/scoop-imux
scoop install imux/imux
```

It installs `imux.exe` and `nu_plugin_imux.exe` from the release archive.
The manifest follows imux's releases by itself (the Excavator workflow).
