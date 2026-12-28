# VisiCore - The Mac Pack Extension (GPU)

[![Latest release][badge-latest]][latest] [![License][badge-license]][license]

## About this Pack

This extension adds GPU, power, temperature, and memory readings from Apple
silicon Macs to [VisiCore - The Mac Pack][core]. You can also use it alone, or
with the [Power extension][power]. It suits Macs that run GPU work, such as
local AI models. Each Source is off by default.

## Deployment

For the macmon Source, first install [macmon][macmon] on each Mac, for example
with `brew install macmon`.

1. Turn on the Sources you need.
2. Route the events to your Destination by `__packsource`.

Every Source sets `__packsource` to the Pack ID and the Source name without
`vct_in_`, for example `vct-visicore-edge-the-mac-pack-gpu-io.macos_macmon`.

Don't select this Pack as a Pipeline in one of your Routes. Its events would be
processed twice.

## Sources

| Source | Command | Default interval |
| --- | --- | --- |
| `vct_in_macos_macmon` | `macmon pipe -s 1` | Every 60 seconds |
| `vct_in_macos_wired_memory` | `vm_stat && sysctl iogpu.wired_limit_mb` | Every 60 seconds |

By default, the macmon Source runs `/opt/homebrew/bin/macmon`. If yours is
elsewhere, change the path in the Source's command.

## Fields

macmon events are JSON with GPU use, power, temperatures, and memory. Wired
memory events get `wired_bytes`, `wired_ceiling_bytes` (the GPU limit), and
`wired_ratio`. There is no ratio when the Mac has no GPU limit set.

All events also get standard [OCSF][ocsf] fields for the product and operating
system.

### If you use Splunk

Set `vct_enable_splunk_fields` to `true` to add an `index`. It is `mac_perf` by
default; change it with `vct_index_performance`.

This also sets the `sourcetype`, which is always the `datatype`. These events
have no `datatype` by default. To set one, add a `datatype` field to
the Source.

## Upgrades

See [Upgrade an Existing Pack][upgrade] in the Cribl docs.

## Release Notes

### Version 0.8.4 - 2026-12-28

- Initial release
- Two Sources: macmon and wired memory
- Named wired memory fields, OCSF fields, and optional Splunk fields
- Sample events for every Pipeline. Personal details are replaced with example
  values.

## Authors

- Jacob Evans - <jevans@visicoretech.com>
- VisiCore Tech - <CriblPacks@VisiCoreTech.com>

## Contributing to the Pack

Open an issue or a pull request in the [GitHub repository][repo], or email
<CriblPacks@VisiCoreTech.com>. VisiCore Tech supports this Pack on a
best-effort basis.

## License

This Pack uses the following license: [Apache 2.0][license].

[badge-latest]: https://img.shields.io/github/v/release/VisiCore/vct-visicore-edge-the-mac-pack-gpu-io
[latest]: https://github.com/VisiCore/vct-visicore-edge-the-mac-pack-gpu-io/releases/latest
[badge-license]: https://img.shields.io/github/license/VisiCore/vct-visicore-edge-the-mac-pack-gpu-io
[license]: https://github.com/VisiCore/vct-visicore-edge-the-mac-pack-gpu-io/blob/main/LICENSE
[core]: https://github.com/VisiCore/vct-visicore-edge-the-mac-pack-io
[macmon]: https://github.com/vladkens/macmon
[power]: https://github.com/VisiCore/vct-visicore-edge-the-mac-pack-power-io
[ocsf]: https://schema.ocsf.io/
[repo]: https://github.com/VisiCore/vct-visicore-edge-the-mac-pack-gpu-io
[upgrade]: https://docs.cribl.io/edge/packs/#upgrading
