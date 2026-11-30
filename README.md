# sigmastar-lib

Pre-compiled SigmaStar Infinity6C MI userspace libraries, used to build Thingino
firmware for SigmaStar Infinity6C (SSC377 / SSC378) cameras.

> **Status: planning.** No binaries are pushed yet. This README states the intended
> contents and layout for maintainer review before the repo is populated.

## Contents (planned)

The MI 3.0 userspace shared libraries — `libmi_sys`, `libmi_venc`, `libmi_isp`,
`libmi_vif`, `libmi_scl`, `libmi_rgn`, `libmi_ai`, and the rest of the `libmi_*.so`
set — that the Thingino raptor-hal Infinity6C backend links against. The "1230"
uClibc drop.

## Layout (proposed)

Mirrors `gtxaspec/ingenic-lib` so one repo can carry multiple libc / toolchain
variants:

```text
lib/<drop>/<libc>/<libc_version>/libmi_*.so
```

e.g. `lib/1230/uclibc/<version>/`. Today there is a single uClibc variant (built with
the SigmaStar GCC 9.1.0 uClibc toolchain; it links under the Thingino GCC-16 uClibc
external toolchain — to be re-confirmed, and a compat shim added only if needed).

## Consumed by

`thingino-firmware` `package/sigmastar-lib` — `SITE_METHOD = git`, `SITE` = this repo,
pinned by commit SHA (Buildroot clones at the pin). The firmware never vendors these
binaries; it fetches them at the pinned commit.

## Provenance & disclaimer

Pre-compiled SigmaStar MI libraries collected from public sources (redistributed at
`johnchia/sigmastar-lib`, pin `cd3c621fd`). Shared for development; mind any licensing
restrictions that apply to the vendor binaries.
