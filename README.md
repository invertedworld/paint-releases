# Paint

A Mac version of the classic Microsoft Paint — the Windows 95/XP one, with the
sixteen-tool box, the twenty-eight colour box, marching-ant selections and the
crunchy aliased pixels.

![Paint](docs/screenshot.png)

## Download

Grab the latest `Paint.dmg` from the [Releases](../../releases) page, open it and
drag Paint to your Applications folder. The app is signed with a Developer ID and
notarised by Apple, so it opens without any Gatekeeper detour. Requires macOS 13
or later; universal for Apple silicon and Intel.

## The tools

| | |
|---|---|
| Free-Form Select, Select | lasso and rectangular marquee; drag to move, which lifts the pixels and leaves the fill colour behind |
| Eraser/Color Eraser | left-drag wipes to the fill colour, right-drag swaps the drawing colour for the fill colour only |
| Fill With Color | scanline flood fill on exact colour match |
| Pick Color | samples a pixel and hands back to the previous tool |
| Magnifier | click to step 1x → 2x → 4x → 6x → 8x, right-click back to 1x |
| Pencil | one pixel wide |
| Brush | twelve presets: three round, three square, three of each slash |
| Airbrush | three spreads, sprays continuously while held |
| Text | drag a box, type, commits when you click away or press Return |
| Line, Curve | five widths; the curve takes the line then two drags to bend it |
| Rectangle, Polygon, Ellipse, Rounded Rectangle | outline, outline + fill, or filled |

The left mouse button draws with the drawing colour and the right button draws
with the fill colour, everywhere — including on the colour box, where left-click
sets the drawing colour, right-click sets the fill colour and double-click
redefines the well.

Hold Shift to lock lines to 45° and boxes and ellipses to squares and circles.
Escape cancels a half-drawn polygon, curve or text box; Delete clears the
selection; the arrow keys nudge it. Canvas size is dragged from the handles on
the right, bottom and corner, or set exactly in Image ▸ Attributes.

Beyond the usual File and Edit menus: **View** has the tool box, colour box and
status bar toggles, the zoom levels, Show Grid (at 400% and up) and View Bitmap.
**Image** has Flip/Rotate, Stretch/Skew, Invert Colours, Attributes, Clear Image
and Draw Opaque. **Colours** opens the system colour picker.

Pictures open and save as PNG, BMP, JPEG, GIF or TIFF, chosen by the extension.

## Notes

Everything is rasterised by hand onto a pixel buffer — Bresenham lines, midpoint
ellipses, scanline flood fill, stamped brush shapes — rather than drawn through
Core Graphics, because antialiased vector strokes are precisely what the original
didn't have.

This repository hosts the builds only; the source is kept private.
