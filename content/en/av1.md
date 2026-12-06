---
title: "av1"
weight: 16
---

# av1 {#av1}

`github.com/go-avkit/av1` is a clean-room AV1 decoder in pure Go, built in
stages S0 to S8. **Stages S0 and S1 (v0.2.0) parse syntax; stage S2 (v0.3.0, v0.3.1)
reconstructs intra frames before the loop filters; stage S4 (v0.4.0) adds the
post-filters; stages S5 and S6 (v0.5.0) add inter prediction, so inter frames
are decoded end to end; stage S8 (v0.6.0) checks profiles 0 to 2 and passes all
2763 Argon conformance streams**, see [Intra reconstruction](#intra),
[Post-filters](#postfilter), [Inter frames](#inter) and
[Profiles, limits and conformance](#profiles). S0 and S1 cover OBU headers and Section 5 or Annex B streams, the sequence header,
the frame header with its decoder state, and the tile syntax of every frame
type (the `block` package: intra and inter mode info, reference frames, the
motion vector stack, motion field estimation, intra block copy, palette,
transform sizes and types, coefficients). It is not yet behind
[`decode`]({{< relref "decode.md" >}}).

## Using it {#using-it}

```go
units, err := obu.ParseSection5(data, obu.Limits{}) // or obu.ParseAnnexB
var dec header.Decoder
for _, u := range units {
    res, err := dec.Decode(u)
    // res.Seq, res.Frame and res.Tiles carry what the OBU held
}
```

Every size and count read from the stream is bounded by a `Limits` value and
refused with a `LimitError`; a short payload returns `ErrTruncated`.

Tiles are parsed with `block`:

```go
f, err := block.NewFrame(seq, fh, slots) // slots: *block.FrameState per reference slot
st, err := block.DecodeTileFrame(f, tileNum, tileData, &cdfs)
// st.Symbols, st.BitsConsumed; cdfs now holds the adapted CDFs
state := f.State() // keep it in the slots the frame refreshes
```

Motion vectors are exact. Intra frames are also reconstructed (next section),
and inter frames since v0.5.0 (see [Inter frames](#inter)).

## Intra reconstruction {#intra}

From v0.3.0 the `recon` package holds the dequantiser (with quantizer
matrices), every inverse transform (DCT 4 to 64, ADST 4/8/16, identity,
Walsh-Hadamard for lossless), the intra predictors (DC, Paeth, smooth,
directional with edge filter and upsampling, filter-intra), chroma from luma and
the palette predictor, for 8 and 10 bits, 4:2:0 and monochrome at v0.3.0 (4:4:4
was fuzzed, with no oracle; 12 bits and 4:2:2 and 4:4:4 are decoded since S8,
and which Argon streams reach them was not measured, see [below](#profiles)). `block` predicts and reconstructs while it parses:

```go
st, err := block.DecodeTileFrame(f, tileNum, tileData, &cdfs)
y := f.Plane(0) // CurrFrame as uint16, after the last tile, before any loop filter
```

The code is scalar; SIMD kernels are tracked in
[go-avkit/av1#6](https://github.com/go-avkit/av1/issues/6).

## Post-filters and the decoder {#postfilter}

From v0.4.0 the `postfilter` package ports, literally from the specification,
the deblocking filter (7.14), CDEF (7.15), super-resolution (7.16), loop
restoration (7.17, Wiener and self-guided) and film grain synthesis (7.18.3,
applied to a copy so references stay clean). `Pipeline.Run` does not allocate
once warm. The root package ties it together:

```go
dec := av1.Decoder{Limits: av1.Limits{}}
pics, err := dec.Decode(temporalUnit) // key, intra-only, inter and intra block copy frames
```

`Decode` returns the shown pictures; `OperatingPoint` selects the layers kept.
`block.NewFrame` still allocates for every frame.

## Inter frames {#inter}

From v0.5.0 (stages S5 and S6) `Decode` no longer refuses inter frames or
`show_existing_frame`. The decoder keeps the reference slots and applies the
reference updates, predicts motion vectors, and implements inter prediction
(7.11.3): reference scaling, block, global and local warp, overlapped block
motion compensation (OBMC), the compound modes (average, distance, wedge and
difference-weighted), inter-intra and the masks, plus the inter-specific inputs
of the loop filter and CDEF. Reference scaling bounds are enforced (5.9.7), and
`show_existing_frame` checks the size, format and bit depth of the frame it
shows.

Known gaps (v0.6.0):

- There is no buffer pooling: `block.NewFrame` allocates for every frame.
  `AllocsPerRun` tests assert that `Pipeline.Run`, `recon.Inverse2D`, film grain
  synthesis and loop restoration do not allocate once warm.
- The code is scalar; SIMD is tracked in
  [go-avkit/av1#6](https://github.com/go-avkit/av1/issues/6).
- The libaom vectors do not check invalid local warp, BILINEAR interpolation in
  inter frames, superres, 12-bit, 4:2:2, 4:4:4, or intra block copy followed by
  inter frames; see the Argon suite below.

When one temporal unit shows several frames (v0.5.0 returned pictures that
aliased one pipeline buffer and overwrote each other), the pictures are now
copied out of the pipeline, so they stay valid until the next call to `Decode`.

## Profiles, limits and conformance streams {#profiles}

v0.6.0 (stage S8) decodes profiles 0, 1 and 2: up to 12 bits, 4:2:0, 4:2:2,
4:4:4 and monochrome; the profile parsing itself did not change since v0.5.0, S8
checks it against the Argon streams. Super-resolution denominators 9 to 16 are
accepted; v0.5.0 refused them, which failed 1150 Argon streams.

`Decoder.Limits` bounds what a stream may make the decoder allocate. The zero
value is the level 6.3 maxima (35651584 samples, 16384 by 8704, 128 tiles, 16
tile columns), and the caps are on by default. `av1.RelaxedLimits()` (or
`header.RelaxedLimits`) is the opt-in: frames up to 65536 per side, 2^27 samples
and 64 x 64 tiles, for conformance streams that deliberately exceed the levels.
The memory cap stays enforced, and the upscaled superres width is checked
against the same limits.

```go
dec := av1.Decoder{Limits: av1.RelaxedLimits(), AllLayers: true}
```

`AllLayers` outputs one picture per spatial layer instead of only the highest
layer of the operating point (7.18.1), as the Argon md5 is computed. The
pictures a temporal unit shows are detached from the pipeline buffers, and that
copy is budgeted: a temporal unit may hold at most 32 x `MaxPicSize` samples,
beyond which `Decode` returns a `*header.LimitError` (a `show_existing_frame`
OBU is a few bytes and may show a slot many times). The mi-unit arrays are sized
from the rounded-up dimensions, so `block` re-checks a frame against caps that
include that rounding.

**Argon coverage suite (v2.1, base and extended profiles): all 2763 streams
match their reference md5 at v0.6.0, against 1324 at v0.5.0**, with
`RelaxedLimits` and `AllLayers`. This was measured locally with a harness
outside the module; the Argon streams are not redistributed and CI does not run
them. No speed figure is given: the comparison with dav1d is not measured yet.

## What it claims, and how it was checked {#claims}

The parsers were written from the AV1 specification alone. The oracle is a set
of 242 conformance vectors whose header fields and header bit counts were
dumped by a reference decoder used as a black box; **all 242 match**. The
parsers are also fuzzed (including a differential fuzz against `mp4ff`), and a
mutation sweep deletes every refusal in turn: each deletion is caught by a test.

For tiles (S1), a second set of goldens records, for every frame of the same 242
vectors, the tile size, symbol count, bits consumed and the hash of the
end-of-frame CDFs; **all 242 match**, inter frames and intra block copy
included. The tile parser is fuzzed (corpora committed).

For reconstruction (S2), the planes of the 283 key and intra-only frames of the
same vectors are hashed and compared with the reference decoder run with its
loop filters off: **all 283 match**. The two frames of
`av1-1-b8-16-intra_only-intrabc-extreme-dv` need intra block copy prediction,
added in v0.3.1 ([go-avkit/av1#7](https://github.com/go-avkit/av1/issues/7)). Each
`recon` function is also checked against a second transcription of the
specification, and the tile decoder is fuzzed with quantizer matrices and
lossless coding.

For the post-filters (S4), `TestPostFilterGoldens` compares every stage of the
283 intra frames with the reference hashes: **all match**. `TestAllIntraMD5`
compares decoded pictures with libaom's per-frame `.md5`
(`av1-1-b8-02-allintra`, the key frames of the size matrix, film grain at 8 and
10 bits, quantizer-00, monochrome, and the two intra block copy frames):
**all match**. `FuzzDecode` and `FuzzPipeline` ran 60 s each without a finding
(corpus committed), and a bomb test asserts a typed `LimitError` under a memory
limit.

For inter frames (S5 and S6, v0.5.0), `TestLibaomMD5` decodes all 240 libaom
`av1-1-b8` and `av1-1-b10` vectors and compares every picture with the vector's
per-frame md5: **all match**, with an empty pending list.
`TestInterReconGoldens` passes all 633 frames. `FuzzDecode` decodes a live key
frame, then mutated inter temporal units (corpus committed), and the new
refusals in `recon/inter.go` are swept by `mutsweep`: each deletion is caught.

What the oracle does not cover:

- **Inter frames**: invalid local warp, BILINEAR interpolation in inter frames,
  and intra block copy followed by inter frames have synthetic tests only in
  CI. The 2763 Argon streams all match their md5 (measured locally, not in
  CI); which of the streams reach these tools was not measured.
- **12-bit, 4:2:2 and 4:4:4** have no libaom vector; which of the Argon
  streams use them was not measured (see above), and CI does not run those.
- **Super-resolution**: no libaom vector uses it, so it is a literal port with
  fuzzing, checked by the Argon streams that use it (measured locally).
- **4:4:4 and monochrome post-filters**: synthetic tests only (monochrome key
  frames are also covered by the monochrome vectors).
- **Film grain**: only two intra outputs are checked.
- **Quantizer matrices** (`using_qmatrix`): no available vector sets the flag,
  so they are tested with hand-built bitstreams only and are not oracle-checked.
- **SVC L2T1 and L2T2** are compared against the 16-frame list.
- **Matroska** vectors use the remuxed IVF files.
- **Annex B** is covered by a round trip from Section 5.
- Header bit counts exclude trailing and alignment bits; tile-group bits and
  redundant headers are not logged by the oracle.

Header parsing cost against the reference decoder is not measured yet.
