# Notes

The tree is Apple's ICU release as published at
https://github.com/apple-oss-distributions/ICU, unmodified, plus Darling's
`darling/` directory, except the six files that carry the ppc slice's
`DARLING_NO_OS_LOG` guards around the `os/log.h` include (`common/cmemory.cpp`,
`common/uniset.cpp`, `i18n/coll.cpp`, `i18n/rematch.cpp`, `i18n/smpdtfmt.cpp`
and `i18n/usearch.cpp`). `icuSources` links to `icu/icu4c/source`, the path at
which Darling's build and SDK find the ICU sources and headers.

* `darling/CMakeLists.txt` builds libicucore. Its source list,
  `darling/icucore_sources.cmake`, holds the sources of the objects that Apple's
  makefile links into the library (`stubdata`, `common`, `i18n` and `io`); after
  updating the sources, regenerate it from the object files of a host build
  (below) and check the flags against the `CFLAGS`/`CXXFLAGS` of the makefile.
* The data package `darling/data/icudtXXl.dat.xz` is built from these sources.
  Run `darling/scripts/build_icusources.sh`; it builds ICU on the host and
  leaves the package in `tmp/build/data/out`. Then:

```bash
xz -9e -c tmp/build/data/out/icudt78l.dat > darling/data/icudt78l.dat.xz
```

  The `.xz` file is stored in git LFS (see `.gitattributes`).

## ICU-76142.5.1.200

The current tree: the release after ICU-76142.4.7, commit `b7321cfa` of
https://github.com/apple-oss-distributions/ICU (2026-06-05). It carries the
word-break Apple override of rdar://170769853 (`:`, U+FE55 and U+FF1A are no
longer `$MidLetter`) together with the Finnish and Swedish `word_fi_sv` rules,
and the fix for the day-period SIGSEGV of rdar://170463660
(`i18n/dayperiodrules.cpp`, inside `#if APPLE_ICU_CHANGES`). No makefile
changed, so `darling/icucore_sources.cmake` is unchanged.

The data package is rebuilt from this tree with
`darling/scripts/build_icusources.sh`. Against the ICU-76142.4.7 package it
differs only in `brkitr/word.brk`, `brkitr/fi.res` and `brkitr/sv.res`.
`icudt78l.dat` SHA-256:
`1e92a10cb251bcc0ad61f2994babcca44628b44003fbf71325cd3bf3691f0dbd`.

## ICU-76142.4.7 (macOS 26.4)

ICU 78.1. `icudt78l.dat` SHA-256:
`aaa258f9b1727443c4297da7120ba26b2d8382608e7a41297d8b49e530e811c3`.
