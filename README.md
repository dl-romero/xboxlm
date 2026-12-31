# xboxLM

**xboxLM** is a tiny language model that runs on an original Xbox (2001). **Duke** is the agent you chat with, built on it,
inside **XBOX AI**, a homebrew app for modded consoles. Everything runs on the Xbox itself; no cloud service is used.

This repository holds the **model and library files** that XBOX AI checks for updates. It does not hold the app's source.

**Current version: Merced (0.01)**, built into the app. See the [changelog](CHANGELOG.md).

## Use at your own risk

Duke has limited training and can be wrong. There is no warranty. You alone are responsible for any damage or data loss,
and no one else may be held responsible. Check anything about BIOS flashing, wiring or drives against a trusted guide
before you act on it. The help articles have not been independently verified.

## What Duke can do

- **Read this console live:** BIOS, serial number, revision, hard drive, free space, RAM, temperature, kernel, MAC address.
- **Run diagnostics:** read-only health checks.
- **Control the console:** eject and close the tray, set the front light, restart and power off (the last two ask first).
- **Answer from a library** of 202 articles on mods, BIOSes, errors, repairs and Xbox history.
- **Look up 989 Xbox games**, 933 of them with a description.
- **Follow up:** after one answer, ask "how do i install it" or "who made it".

The app also carries a small topic picker and an index of XBINS releases. Those ship with the app only and are not in this repository.

## The model

| | |
|---|---|
| Type | small transformer, Llama style |
| Size | 3 layers, 4 heads, width 64, vocabulary 338, context 256 tokens |
| File | about 0.7 MB |
| Runs on | the Xbox's 733 MHz processor, not the graphics chip; works in a stock 64 MB console |

The model is trained to read a question and pick what to look up. Facts come from the console or the library, not from the
model's memory. It does not hold a conversation and only knows about the original Xbox.

## Files

| File | What it is |
|---|---|
| `version.txt` | `version N Name`, then one line per file: name, size in bytes, CRC-32 |
| `versions.txt` | number and name of each available version |
| `model.bin` | the model weights |
| `tokenizer.bin` | the tokenizer that goes with that model (always update both together) |
| `kb.txt` | help articles, one per line, tab separated: title, search words, text |
| `games.txt` | game list and descriptions, one per line, tab separated |

## Installing and updating

Merced comes with the app, so there is nothing to download. In XBOX AI press **Y** for About, then **X** to check for
updates. It reports that Merced (0.01) is already installed. Updates are read from this repository's
[releases](https://github.com/dl-romero/xboxlm/releases), over HTTPS, and each file is checked against `version.txt`.

## Publishing a new version

1. Raise the number (it must be higher than the last) and write `version.txt` with the new sizes and CRC-32 values.
2. Attach `version.txt`, `versions.txt` and all four data files to a release tagged `vN`, marked latest.
3. Add the version to [CHANGELOG.md](CHANGELOG.md).

## Version names

| Version | Name | Status |
|---|---|---|
| 0.01 | Merced | released, built into the app |
| 0.02 | San Diego | name reserved |
| 0.03 | El Cajon | name reserved |
| 0.04 | Portland | name reserved |

## Credits and licences

- `games.txt` and parts of `kb.txt` are adapted from [Wikipedia](https://en.wikipedia.org), including
  [List of Xbox games](https://en.wikipedia.org/wiki/List_of_Xbox_games) and
  [Xbox (console)](https://en.wikipedia.org/wiki/Xbox_(console)), under
  [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
- The XBOX AI interface is built on [Theseus](https://github.com/MrMilenko/Theseus) by Milenko of TeamUIX (GPL-3.0).

This is a personal hobby project. It is not affiliated with or endorsed by Microsoft. Xbox is a trademark of Microsoft.
