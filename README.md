# BroadVoice16 / BroadVoice32 reference source

Mirror of the Broadcom BroadVoice16 (BV16) and BroadVoice32 (BV32) open-source
reference codecs, version 1.2 (revision date 5 October 2012).

Broadcom's original download location is no longer available. These files were
recovered from copies of the original distribution zips and are hosted here so
that projects which depend on them (for example
[asterisk-broadvoice](https://github.com/traud/asterisk-broadvoice)) keep
working.

## Contents

| Directory         | Codec | Source                              |
|-------------------|-------|-------------------------------------|
| `BroadVoice16/`   | BV16  | `BroadVoice16OpenSource.v1.2.zip`   |
| `BroadVoice32/`   | BV32  | `BroadVoice32OpenSource.v1.2.zip`   |

Each directory is the unmodified contents of the corresponding zip, including
floating-point and fixed-point ANSI-C implementations, test vectors, build
files and the `.doc` description. The two codecs share a number of
near-identical `bvcommon/` files; they are deliberately kept separate and
unmodified, exactly as Broadcom shipped them.

## Pinned / stock version

The tag `v1.2-stock` is the pristine, unmodified import. Anything built against
that tag is exactly what Broadcom distributed. Later changes (if any) are made
in separate commits and tagged separately.

## Original archives

The original zips are attached to the
[`v1.2-stock` release](https://github.com/marrold/BroadVoice/releases/tag/v1.2-stock):

- BV32: https://github.com/marrold/BroadVoice/releases/download/v1.2-stock/BroadVoice32OpenSource.v1.2.zip
- BV16: https://github.com/marrold/BroadVoice/releases/download/v1.2-stock/BroadVoice16OpenSource.v1.2.zip

These URLs are stable and the zips are byte-identical to Broadcom's. Prefer
them (and verify the checksums) over GitHub's auto-generated source archives.
SHA-256 checksums:

```
6923c6aa21e445a9a3a7faec794333862b3a271ba26650f91dea161ce76d24c2  BroadVoice32OpenSource.v1.2.zip
56bb104ff730d3d19ff179e501b0b775213975ecbd6d94eb9727980504419860  BroadVoice16OpenSource.v1.2.zip
```

## Licence

The source is Copyright 2000-2012 Broadcom Corporation and is provided under
the GNU Lesser General Public License, version 2.1 (see [COPYING](COPYING) and
[NOTICE](NOTICE)). Some files also contain code from McGill University
(P. Kabal), under the notice in those files. Licence headers in the source
files must be preserved.

This repository is not affiliated with or endorsed by Broadcom. "BroadVoice" is
a registered trademark of Broadcom Corporation. No patent licence is stated in
the distributed files; this repository makes no claims about patents.
