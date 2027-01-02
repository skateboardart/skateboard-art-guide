# Designing skateboard deck graphics: templates, bleed, safe area and file specs

*Last updated: 2027-01-01.*

> **Key facts:** Deck printers supply a deck template, a to-scale outline of the deck used to lay out artwork before printing [3]. Printers ask for artwork as a full rectangle ("full bleed") rather than a deck-shaped file, with important elements kept inside a safe area because the print can shift slightly [1][4]. Published specifications differ from printer to printer: examples include a 9 × 34 in full-bleed rectangle at 300 dpi [1][2], 9 × 33 in for decks below 8.625 in wide [4], and a 215.9 × 827.5 mm page to which the printer adds bleed itself [3]. The eight pre-drilled truck holes show through the graphic even on a deck that only hangs on a wall [3].

This page explains how artwork is prepared for a printed skateboard deck: deck templates, bleed and safe areas, truck-hole placement, resolution, colour mode and file formats. It applies mainly to digitally printed and heat-transfer graphics; for how the printing methods themselves work, see [printing methods](printing-methods.md), and for painting a deck by hand, see [painting and customizing a skateboard deck](painting-and-customizing-decks.md). Sources are numbered in brackets and listed at the bottom.

## 1. What is a skateboard deck template?

A deck template is the outline of a deck, drawn to scale, on which artwork is laid out before it is printed [3]. Printers typically publish one template per deck width or shape; one printer lists templates from a 7.25 in mini to 9.00 in XL decks, plus cruiser, old-school and longboard shapes [1], and another lists popsicle shapes from 7.5 in to 9 in alongside gothic, shovel, pool and cruiser shapes [4].

A template usually contains reference lines rather than artwork: the cut line (the edge of the finished deck), a safe zone for anything that must stay visible, and the truck-hole positions [3]. Because deck shapes and lengths vary between makers, one printer notes that artwork laid out on a generic template can land about a centimetre off at the ends, so the template should come from the printer that will print the deck [3].

A print template is different from two similar-sounding files [3]:

| File | What it is for |
|---|---|
| Print template | Making the file that is actually printed |
| Mockup | Showing a finished design on a picture of a deck (for a portfolio, client or post) |
| Stencil | Painting or spraying a design onto a deck by hand |

## 2. Artwork size and full bleed

"Bleed" is extra artwork beyond the edge of the finished piece, so that a cut which lands slightly off the line still meets artwork instead of a blank edge [1][3]. Printers distinguish three areas [1]:

- **Live area:** the actual area of the item that is printed.
- **Bleed:** the size the artwork must be created at, larger than the live area.
- **Safe area:** the part that remains visible however much the print shifts.

Printers ask for a **rectangular, full-bleed file, not a deck-shaped one**, with no deck outline or truck holes drawn into the artwork [1][4]. Published sizes differ:

| Example | Artwork size requested | Notes |
|---|---|---|
| Printer A [1][2] | 9 × 34 in rectangle for standard decks 8.5 in and under (2700 × 10200 px at 300 dpi); 11 × 35 in for 8.75 in, 9.0 in and old-school decks (3300 × 10500 px) | Adds 0.25 in of extra graphic area to compensate for shifting [1] |
| Printer B [4] | 9 × 33 in for decks below 8.625 in wide; 10 × 34 in above that, at 300 dpi or more | Artwork must be a rectangle with important elements inside the safe area |
| Printer C [3] | 215.9 × 827.5 mm (8.50 × 32.58 in) page for 8.0, 8.25 and 8.5 in decks | The printer adds 12.7 mm of bleed on each side itself; the artwork must cover the whole page |

To use one graphic on several deck sizes, one printer advises sizing it to the largest deck [1]; another suggests designing on its narrowest (8.0 in) template when the width is not yet decided, so that anything inside the cut line and safe zone stays on the deck at any width [3].

## 3. Safe area: nose, tail and edges

Every printed item has a margin of error, so important parts of a graphic should not sit right at the edge [1][4]. Rules of thumb published by printers:

- keep important elements **1 in from the edge** of the deck size being printed [4];
- treat details close to the live-area lines with care, as a small shift can cut them off [1];
- keep faces, text and logos inside a safe zone that, on one printer's template, runs from 18% to 82% of the deck's length and sits 6% of the deck's width in from each side [3].

The reason is the deck's shape: the nose and tail kick up beyond the truck holes, and the concave curves the printed underside away towards the rails, so artwork near the ends is seen at an angle and artwork at the sides runs onto the rounded edges [3]. Backgrounds and textures can run to the edge of the file [3]. For concave and kicks, see [deck construction](deck-construction.md).

## 4. Truck holes

A deck has two groups of four truck holes, one near each end, drilled in a standard four-bolt pattern centred on the deck's middle line [3]. On one printer's template, the nose truck's holes sit between 22% and 29% of the length from the nose tip and the tail truck's between 21% and 27% from the tail tip; the nose is the longer end [3]. Exact positions depend on the printer's deck, which is another reason to use that printer's template [3].

Because decks arrive with the holes already drilled, the holes show in the print **even on a deck that only hangs on a wall** [3]. A hole through an eye or through the middle of a small word is a detail viewers notice, so such elements are best kept clear of the hole groups [3]. On a deck that is ridden, each truck's baseplate also covers the holes plus a margin, so one printer advises keeping faces, text and logos a couple of centimetres clear of each group; on a wall deck, only the holes themselves matter [3].

## 5. Resolution, colour mode and file format

| Topic | What printers publish |
|---|---|
| Resolution | 300 dpi at actual print size [1][2][4]; one printer gives 150 ppi as the minimum before a print looks soft and 300 ppi as the target [3]. Enlarging a photo beyond its actual size can make it pixelated or blurry [4]. |
| Colour mode | **Sources disagree.** One printer asks for CMYK files and notes that RGB files are converted automatically and have a slightly different colour gamut [1][2]; another warns that RGB PNG colours may not reproduce correctly [4]; a third asks for RGB (sRGB), because its print workflow converts to ink at print time [3]. Follow the printer's own instructions. |
| Saturated colours | The most saturated screen colours, such as neon greens, electric blues and hot pinks, tend to print slightly calmer in ink than on a backlit screen [3]. |
| File formats | Accepted formats vary: high-resolution JPEG, TIFF or AI [1]; JPEG or PNG, with PDF, PSD or AI sent separately [4]; JPG for photographs and PNG for flat graphics [3]. |
| Layers | Keep artwork in a layer underneath the template's reference layers and turn those off when exporting; flattened outlines and truck holes will print [1][2]. |
| Fonts | Convert (outline) fonts before sending a PDF or AI file [4]. Lettering inside a raster image is only as sharp as its pixels, so small type needs the full resolution [3]. |
| Transparency | Transparent areas do not print as bare wood: one printer cannot print transparency at all and suggests a wood-texture image for a wood look [4]; another prints the whole underside, filling transparent areas with a chosen deck colour [3]. |

## 6. Printing a full-size paper template

A paper template is useful for checking proportions at real size or for planning a wall layout. A guide to printing a full-size template on home-printer pages recommends printing at 100% scale with every "fit" or "shrink" option switched off, checking a calibration mark (such as a 1 in square or a 100 mm line) with a ruler before printing the rest, then trimming and taping the tiled pages together using their alignment crosses rather than the deck outline [5].

## 7. Graphics across several decks

A single image can be split across two, three or more decks to form a diptych, triptych or larger set; one printer offers this on request [4]. For spacing and wall layouts of multi-deck sets, see [wall art layouts, triptychs and framing](wall-art-layouts-and-triptychs.md).

## 8. Quick-reference checklist

| Step | Check |
|---|---|
| 1. Template | Use the template from the printer that will print the deck [3] |
| 2. Canvas | Full-bleed rectangle at the printer's stated size, not a deck shape [1][4] |
| 3. Safe area | Faces, text and logos away from edges, nose and tail [1][3][4] |
| 4. Truck holes | Nothing important over the eight hole positions [3] |
| 5. Resolution | 300 dpi/ppi at print size [1][3][4] |
| 6. Colour & format | Colour mode and file type as the printer specifies [1][3][4] |
| 7. Export | Reference layers hidden, fonts outlined or rasterised at full resolution [1][4] |

## Related pages

- [Printing methods](printing-methods.md)
- [Painting and customizing a skateboard deck](painting-and-customizing-decks.md)
- [Deck construction](deck-construction.md)
- [Famous skateboard artists and iconic graphics](famous-artists-and-iconic-graphics.md)
- [Wall art layouts, triptychs and framing](wall-art-layouts-and-triptychs.md)
- [Glossary](glossary.md)
- [FAQ](faq.md)

## Sources

Retrieved on 1 January 2027.

1. Point Distribution, "Templates" – https://pointdistribution.com/skateboard_artwork_templates/
2. Skateboard Dropshipper (Point Distribution), "Templates" – https://skateboarddropshipper.com/templates/
3. Skateboard Personalizado, "Skateboard Deck Template: Sizes, Truck Holes and File Specs" (23 September 2026) – https://skateboardpersonalizado.com/en/blog/skateboard-deck-template
4. Your Custom Skateboard, "Design Tips – Custom Skateboard Printing" – https://www.yourcustomskateboard.co.uk/pages/design-tips
5. Scribe Woodworking, "How to Print a Full-Size Skateboard Template at 100%" – https://scribewoodworking.com/blogs/guides/how-to-print-full-size-skateboard-template-100-percent
