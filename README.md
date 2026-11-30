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

## Layout

Matches `gtxaspec/ingenic-lib` — the package `.mk` resolves
`<family>/lib/<drop>/<libc>/<gcc>/`:

```text
infinity6c/lib/1230/uclibc/9.1.0/*.so
```

The "1230" drop, uClibc, built with SigmaStar's GCC 9.1.0; the libraries link under
the Thingino GCC-16 uClibc external toolchain. Keeping the drop's path means the
firmware package references this repo by `SITE` + pin alone.

## Consumed by

`thingino-firmware` `package/sigmastar-lib` — `SITE_METHOD = git`, `SITE` = this repo,
pinned by commit SHA (Buildroot clones at the pin). The firmware never vendors these
binaries; it fetches them at the pinned commit.

## License & provenance

The repository packaging (this README and the layout) is **MIT** — see `LICENSE`.
The pre-compiled SigmaStar MI libraries themselves are **vendor-proprietary**:
collected from public sources (redistributed at `johnchia/sigmastar-lib`, pin
`cd3c621fd`), shared for development. SigmaStar grants no public license for them;
mind any licensing restrictions that apply to the vendor binaries.
