#### PLOTQUAD
```basic
PLOTQUAD variable, x0, y0, x1, y1, x2, y2, x3, y3
````

Map a previously loaded sprite (handle from [SPRITELOAD](/brainboxdotcc/retro-rocket/wiki/SPRITELOAD)) onto the quadrilateral defined by four X,Y coordinate pairs. The sprite’s full image is used.

**Key behaviour**

* **Perspective-correct**: the mapping uses a projective transform (homography), so foreshortening looks natural (it is *not* a simple affine stretch). This lets you “lay” a sprite onto slanted floors, walls, etc.
* **Convex quads**: the four points should form a convex shape. Self-intersecting ("bow-tie") or zero-area quads have undefined results.
* **Winding-agnostic**: points may be clockwise or anti-clockwise; order does not matter as long as the quad is convex.
* **Transparency**: matches `PLOT`. Only fully opaque source pixels are drawn; semi-transparent pixels are treated as transparent (no alpha blending).
* **Clipping**: points may be off-screen; only visible pixels are drawn.

**Parameters**

* `variable` - Variable containing a sprite handle returned by `SPRITELOAD`.
* `x0, y0, x1, y1, x2, y2, x3, y3` - Screen coordinates (integer expressions) of the quad's corners.

**Performance notes**

* Cost is roughly proportional to the quad’s screen area. It is naturally slower than `PLOT`.
* For animations, clear only the region you drew last frame (e.g. with a small `RECTANGLE`) rather than calling `CLS`, especially at high resolutions.
* There is no Z-buffer. If you draw overlapping quads, the last one wins; sort your quads back-to-front if you need correct layering.

**Sampling**

* Nearest-neighbour sampling is used. Large upscales will look blocky; consider higher-resolution sprites if you need crisper results.

**Examples**

```basic
REM Upright billboard
PLOTQUAD s, 100,60, 220,60, 220,220, 100,220

REM Foreshortened floor tile
PLOTQUAD s, 60,180, 260,180, 220,120, 100,110

REM Diamond / 45° rotation
PLOTQUAD s, 160,60, 260,140, 160,220, 60,140
```

<img width="561" height="238" alt="image" src="https://github.com/user-attachments/assets/d6ae6888-46db-42ee-be95-d96c888dc1b5" />

