# PixInsight 1.9.6 PCL snapshots

## PCL 2.15.0 (build 1718)

- PCL version: 2.15.0
- PixInsight core: 1.9.6 build 1718; PCL API version: `0x0188`
- Official repository: <https://gitlab.com/pixinsight/PCL>
- Snapshot commit: [7122c29e04ec6acf3825054f415b59ce5c83c9dc](https://gitlab.com/pixinsight/PCL/-/commit/7122c29e04ec6acf3825054f415b59ce5c83c9dc)
- Downloaded archive: [PCL source ZIP](https://gitlab.com/pixinsight/PCL/-/archive/7122c29e04ec6acf3825054f415b59ce5c83c9dc/PCL-7122c29e04ec6acf3825054f415b59ce5c83c9dc.zip)
- Downloaded ZIP SHA-256: `3F1D44DBABCF2D2044DFE693757CD3DECD7AC911A4593D1B531A0B3A11B5F7D3`
- Extracted path: `sdk/PCL/1.9.6/PCL-2.15.0/`

The extracted source snapshot includes the PCL headers and sources, required
third-party library sources, open-source standard modules, and their platform
build files. Its README documents Windows project files for Visual C++ 2022
(`vc17`) and requires C++20 support. Read the snapshot `README.md`,
`COPYING.md`, and `LICENSE` before using or redistributing it.

The PixInsight Makefile Generator is distributed with PixInsight core
installations, not in this PCL source archive. Use the generator from the
matching PixInsight installation if needed.

This snapshot is identified for PixInsight 1.9.6. The snapshot by itself does
not demonstrate that the current PSCM source builds or runs in that host.
Build and test the module with the matching PixInsight/PCL pair before
claiming compatibility.

## PCL 2.17.0 (build 1727 installation)

- Source: a user-provided PixInsight 1.9.6 build 1727 installation.
- PCL version: 2.17.0; PCL API version: `0x018A`.
- Local path: `sdk/PCL/1.9.6/PCL-2.17.0/`.
- The installation's `include/`, `src/pcl/`, and `src/3rdparty/` trees were
  copied locally, excluding platform build-output directories named `x64`
  and `arm64`. The PCL 3.0 license was copied to `LICENSE-PCL-3.0`.
  This is an installation-derived development snapshot, not a complete
  upstream source archive; installed binaries and libraries were not copied.
- `include/pcl/api/APIInterface.h` SHA-256:
  `F49AB7228E30D52ABA46A9631CEAA34E2DA86F6B60A1BB478B4EFFEE536EBAF8`.
- The executable's Windows file version identifies 1.9.6 but does not expose
  the build number; build 1727 is the installation version supplied by its
  owner.

PixInsight 1.9.6 build 1725 uses API `0x018A` and Qt 6.8.10. Modules built
with its class library do not load in build 1723 or earlier, according to the
[build 1725 release notes](https://pixinsight.net/dev/index.php?articles/pixinsight-1-9-6-build-1725-released.36/).
PCL 2.17.0 has not been independently tested on build 1725.
