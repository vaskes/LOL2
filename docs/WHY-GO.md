# Why Go — the engine language and the software renderer

[Back to README](../README.md)

**Short answer: the acceptance criterion is pixel identity with the oracle, and
pixel identity is reached in software — the port layer renders every frame on
the CPU and only blits the finished frame into the host window.  With the GPU
out of the picture, the language is about the port layer, not about rendering,
and Go is already there.**

## The oracle decides the architecture

The oracle is the original *Lands of Lore: Guardians of Destiny* (1997).  The
engine's acceptance criterion is **full pixel parity**: the same frame, pixel
for pixel, up to the gate **MAE <= 22** on the reference frame (the default
W322 is at **MAE 17.2763** on frame06; the title movie is at MAE 0.0,
237/237 frames).

The oracle's renderer is 1997 software rendering for VGA: 640x400, 8-bit
palette indices, a per-pixel wall/floor/EMIT7 pipeline, a shade LUT at
`0x530000`, mip select — all integer arithmetic and table lookups.  Every
quirk of that arithmetic is part of the picture, and the error budget (MAE) is
spent on the parts of that model still being reverse-engineered.

## All rendering is software, in the port layer

The port reproduces that model on the CPU — also with integer arithmetic and
the same tables — into its own **software framebuffer** (the 640x400 surface).
There is no GPU rasterizer and no shader in the path: a GPU's float math, mip
filtering, rounding and blending are a different rounding from 1997, and any
of them would move pixels off the oracle — the opposite of what the gate
measures.

Software rendering also makes the engine testable: any frame can be rendered
headless and compared to the oracle capture (MAE, per-writer residual classes)
without a display, a GPU or a driver.

## Then the frame is blitted into Ebitengine

The presentation layer is **[Ebitengine](https://ebitengine.org/)
(`ebiten/v2`)** — the pure-Go 2D game library.  Once the software frame is
complete, the port copies it into an `ebiten.Image` (`WritePixels`) and draws
it scaled to the window once per frame.  Ebitengine only presents the finished
frame (OpenGL on Linux, Direct3D on Windows) and provides the window and
input; it does not render any game content.  Audio would go through the same
library's audio package, which is not wired yet (see `PROGRESS.md`).

## Why Go fits this engine

* **One language, one toolchain, two platforms** — Linux (test) and Windows x64
  (player) are built from the same source with `go build`; Ebitengine supports
  both backends without CGO or a C/C++ toolchain on the build host.
* **Fast enough for a software renderer** — a compiled language, and 640x400
  of integer/table work per frame is small; the 60 Hz script VM, gameplay and
  the software rasterizer all run in pure Go.
* **Good for the data formats** — `encoding/binary`, slices and structs parse
  the 1997 containers (MIX, LCW, VQA, TE/ODF, saves) directly; the engine is
  20 packages, 72.5k lines of Go plus 67.9k lines of tests (856 test
  functions), all `go test`.
* **Fast iteration** — quick builds and a strict test loop suit the
  wave/reverse-engineering workflow the engine is developed in.

## Why not change the language

Rendering is no reason to: it is software, and the host layer is a single blit
into Ebitengine, so no GPU framework's features are used anyway.  The engine is
already past the pixel-parity gate in Go (~81% of milestone 1); rewriting 72.5k
lines of Go would throw away the parity work already measured and buy nothing
in the picture.
