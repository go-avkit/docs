---
title: "vp8enc"
weight: 16
---

# vp8enc {#vp8enc}

`github.com/go-avkit/avkit/vp8enc` writes WebM video in pure Go, with no cgo and no
libvpx: frames in, a VP8 track in a WebM file out. The bitstream comes from
[`thesyncim/govpx`](https://github.com/thesyncim/govpx) (v0.5.3 from avkit v0.20.3);
the file is written by `container.WebMMuxer`.

## Build with `GOEXPERIMENT=simd` {#simd}

govpx has Go 1.27 SIMD kernels (amd64 AVX2, arm64). They are compiled **only** when the
final program is built with `GOEXPERIMENT=simd`; a plain `go build` runs scalar fallbacks.
A library cannot set the experiment for the programs that import it, so the choice is
yours:

```sh
GOEXPERIMENT=simd go build ./...
```

The output is byte-identical between the two builds, so nothing else changes. CI runs the
suite in both, and one test holds the same output hash in every lane.

Measured at 720p, 800 kbit/s, on one core of an AMD Ryzen 9 7950X (Zen 4):

| preset                 | scalar (plain build) | `GOEXPERIMENT=simd` | gain |
|------------------------|----------------------|---------------------|------|
| good, `CPUUsed` 4      | 40 fps               | 146 fps             | 3.6x |
| default (`CPUUsed` 5)  | 259 fps              | 423 fps             | 1.6x |

The good preset measures 45.60 dB in both builds.
