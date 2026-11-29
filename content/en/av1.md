---
title: "av1"
weight: 16
---

# av1 {#av1}

`github.com/go-avkit/av1` is a clean-room AV1 decoder in pure Go, built in
stages S0 to S8. **Stages S0 and S1 (v0.2.0) parse syntax; stage S2 (v0.3.0, v0.3.1)
reconstructs intra frames before the loop filters**, see
[Intra reconstruction](#intra). Inter prediction and the loop filters are not
there yet. S0 and S1 cover OBU headers and Section 5 or Annex B streams, the sequence header,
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

Motion vectors are exact. Intra frames are also reconstructed (next section);
inter prediction is not implemented.

## Intra reconstruction {#intra}

From v0.3.0 the `recon` package holds the dequantiser (with quantizer
matrices), every inverse transform (DCT 4 to 64, ADST 4/8/16, identity,
Walsh-Hadamard for lossless), the intra predictors (DC, Paeth, smooth,
directional with edge filter and upsampling, filter-intra), chroma from luma and
the palette predictor, for 8 and 10 bits, 4:2:0 and monochrome (4:4:4 is
fuzzed, with no oracle). `block` predicts and reconstructs while it parses:

```go
st, err := block.DecodeTileFrame(f, tileNum, tileData, &cdfs)
y := f.Plane(0) // CurrFrame as uint16, after the last tile, before any loop filter
```

The code is scalar; SIMD kernels are tracked in
[go-avkit/av1#6](https://github.com/go-avkit/av1/issues/6).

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

What the oracle does not cover:

- **Quantizer matrices** (`using_qmatrix`): no available vector sets the flag,
  so they are tested with hand-built bitstreams only and are not oracle-checked.
- **SVC L2T1 and L2T2** are compared against the 16-frame list.
- **Matroska** vectors use the remuxed IVF files.
- **Annex B** is covered by a round trip from Section 5.
- Header bit counts exclude trailing and alignment bits; tile-group bits and
  redundant headers are not logged by the oracle.

Header parsing cost against the reference decoder is not measured yet.
