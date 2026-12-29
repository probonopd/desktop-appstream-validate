# desktop-appstream-validate

Validators for desktop files and AppStream metainfo as single static Go binaries,
used by the tests of [appimage.github.io](https://github.com/AppImage/appimage.github.io).
The same in Python: https://github.com/probonopd/desktop-appstream-validate-python

## Why these exist

AppStream has to be tested on distributions on which the latest official
AppStream tools don't run, or can be built only with great difficulty.

## Download

Each push to `main` that passes the tests is published in the
[v1 release](../../releases/tag/v1) for x86_64 and aarch64, with `SHA256SUMS`,
replacing the earlier build; a breaking change gets a new version. The binaries
are stripped and compressed with [UPX](https://upx.github.io).

## Build

```bash
go test ./...
```

```bash
go build -o dist/ ./cmd/...
```

Both tools are ports that behave like the originals, with these intended differences:

* `desktop-file-validate` follows **desktop-file-utils 0.29** (Desktop Entry
  Specification 1.5). Unknown keys are accepted silently.
* `appstreamcli validate-tree` and `validate` follow **AppStream 1.2.4**. Unknown
  element, attribute and value names are ignored (obvious misspellings get a
  non-failing note), and an ID that is not reverse-DNS is only an info.
  `APPSTREAMCLI_REPORT_UNKNOWN=1` restores the original behaviour. Like the
  original it checks URLs over the network unless `--no-net` is given.
  `.zst` input needs the `zstd` program. No other commands are implemented.

## License

`desktop-file-validate`: GPL-2.0-or-later. `appstreamcli`: LGPL-2.1-or-later.
See the file headers and `LICENSES/`.
