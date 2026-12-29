# polars CLI releases

This repository holds the releases of `polars`, the command line tool that runs SQL on files with
the Polars engine. Its source, issues and pull requests are in
[pola-rs/polars](https://github.com/pola-rs/polars/tree/main/crates/polars-cli).

Linux and macOS:

```shell
curl -LsSf https://install.polars.io/cli/install.sh | sh
```

Windows, in PowerShell:

```powershell
irm https://install.polars.io/cli/install.ps1 | iex
```

Any platform, with [uv](https://docs.astral.sh/uv/) (or `pipx install polars-cli`):

```shell
uv tool install polars-cli
```

To pin a version, put it in the URL: `https://install.polars.io/cli/0.10.0/install.sh`.

## Downloads

Each [release](https://github.com/pola-rs/polars-cli/releases) has an archive per platform, the
installers, and `SHA256SUMS`:

```text
https://github.com/pola-rs/polars-cli/releases/latest/download/polars-cli-<target>.tar.gz
https://github.com/pola-rs/polars-cli/releases/download/<version>/polars-cli-<target>.tar.gz
https://github.com/pola-rs/polars-cli/releases/download/<version>/SHA256SUMS
```

| Platform              | Target                       |
| --------------------- | ---------------------------- |
| Linux x86-64          | `x86_64-unknown-linux-gnu`   |
| Linux x86-64, static  | `x86_64-unknown-linux-musl`  |
| Linux arm64           | `aarch64-unknown-linux-gnu`  |
| Linux arm64, static   | `aarch64-unknown-linux-musl` |
| macOS Intel           | `x86_64-apple-darwin`        |
| macOS Apple silicon   | `aarch64-apple-darwin`       |
| Windows x86-64 (.zip) | `x86_64-pc-windows-msvc`     |
| Windows arm64 (.zip)  | `aarch64-pc-windows-msvc`    |

The `gnu` builds need glibc 2.17 or newer; the static `musl` builds run on any Linux. The x86-64
builds need AVX2, FMA and BMI2 (Intel since 2013, AMD since 2015).

The releases up to 0.9.0 are the earlier `polars-cli`, with an interactive shell. Its source is in
this repository's history.
