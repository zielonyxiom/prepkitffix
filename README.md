```text
>>> import prepkit
>>> help(prepkit)
Help on fork prepkitffix:
```

# prepkitffix

**PrepKit** is a small Windows app and command-line tool that gets game assets ready: it fixes the edge pixels of transparent sprites and normalizes audio loudness. This repository is a fork of [nyaridev/prepkit](https://github.com/nyaridev/prepkit) by nyaridev, copied on 21 October 2026, with no changes of its own <sup>[1]</sup>.

| | |
| --- | --- |
| **Original author** | nyaridev |
| **Upstream** | [nyaridev/prepkit](https://github.com/nyaridev/prepkit) |
| **Written in** | Rust (core, CLI), TypeScript and React (UI), Tauri |
| **Platform** | Windows 10 / 11 |
| **Version** | 0.1.0 |
| **License** | MIT |

```text
Contents
  1  Tools    2  CLI    3  Build    4  References
```

## 1  Tools

| Tool | What it does | Output |
| --- | --- | --- |
| **Pixel Fix** | Fills transparent pixels with the nearest edge colour, so sprites do not get dark fringes when scaled | Overwrites by default, or writes to `fixed/` or `fixed_<name>` |
| **Audio Convert** | Normalizes loudness (RMS -14 dBFS by default, or a peak target) and can convert the format | `normalized/<name>_n.<ext>`, originals untouched |

Audio needs [FFmpeg](https://ffmpeg.org). PrepKit can download it for you.

## 2  CLI

```console
$ prepkit-cli pixel-fix <path> --recursive --output folder
$ prepkit-cli audio-convert <path> --convert ogg
$ prepkit-cli --help
```

`--json` prints one summary object. Exit code `1` means something failed. AI agents can call `prepkit.cmd` from this folder instead; see [AGENTS.md](AGENTS.md).

## 3  Build

Requires Node.js 22+, pnpm and Rust.

```text
start-dev.bat                    run the app in development
build.bat                        build release\PrepKit.exe and release\prepkit-cli.exe
cargo test --workspace           Rust tests
pnpm check                       TypeScript checks
```

Ready-made builds are on the [upstream releases page](https://github.com/nyaridev/prepkit/releases).

## 4  References

<sub>

1. **^** [nyaridev/prepkit](https://github.com/nyaridev/prepkit). Original project, issues and releases.
2. **^** Audio processing by [FFmpeg](https://ffmpeg.org), run but not shipped.

</sub>
