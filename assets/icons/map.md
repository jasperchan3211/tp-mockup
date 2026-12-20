# Jaserie Travel Pillow icon map

This map refers to the landing page at [../../index.html](../../index.html). Each SVG appears in the [preview sheet](index.html).

## Existing icons and glyphs

| Section | Selector or source line | Current icon or glyph | Replacement file |
|---|---|---|---|
| Hero rating | `.hero .rate .stars` (296) | Five stars | [star.svg](star.svg), five copies |
| Hero carousel | `#dots button:not(.on)` (59–62, 302) | CSS dot, six inactive at a time | [dot.svg](dot.svg) |
| Hero carousel | `#dots button.on` (62, 302) | CSS active pill | [dot-active.svg](dot-active.svg) |
| Hero trust row | `.hero .trust > div:nth-child(1) svg` (309) | Truck | [truck.svg](truck.svg) |
| Hero trust row | `.hero .trust > div:nth-child(2) svg` (310) | Shield with tick | [shield.svg](shield.svg) |
| Hero trust row | `.hero .trust > div:nth-child(3) svg` (311) | Chat bubble | [chat.svg](chat.svg) |
| Bundle builder | `#builder .opt[aria-checked=true]:after` (110, 551) | Selected color tick | [check.svg](check.svg) |
| Video marquee | `#videos .mc .zm svg` (339) | Expand arrows, seven clips | [expand.svg](expand.svg) |
| Problem / benefits | `#problem .pi:nth-child(1) svg` (349) | Down arrow, head bob | [head-bob.svg](head-bob.svg) |
| Problem / benefits | `#problem .pi:nth-child(2) svg` (350) | Clock, stiff neck | [stiff-neck.svg](stiff-neck.svg) |
| Problem / benefits | `#problem .pi:nth-child(3) svg` (351) | Two people, stranger's shoulder | [shoulder.svg](shoulder.svg) |
| Problem / benefits | `#problem .pi:nth-child(4) svg` (352) | Box and dash, flat pillow | [flat-pillow.svg](flat-pillow.svg) |
| Mechanism | `#how .anat .pin:nth-of-type(1)`, `#how .leg > div:nth-child(1) i` (364, 371) | 1, raised contoured sides | [contour.svg](contour.svg) |
| Mechanism | `#how .anat .pin:nth-of-type(2)`, `#how .leg > div:nth-child(2) i` (365, 372) | 2, back-of-neck support | [neck-support.svg](neck-support.svg) |
| Mechanism | `#how .anat .pin:nth-of-type(3)`, `#how .leg > div:nth-child(3) i` (366, 373) | 3, memory foam core | [foam.svg](foam.svg) |
| Mechanism | `#how .anat .pin:nth-of-type(4)`, `#how .leg > div:nth-child(4) i` (367, 374) | 4, washable cover | [wash.svg](wash.svg) |
| Mechanism | `#how .anat .pin:nth-of-type(5)`, `#how .leg > div:nth-child(5) i` (368, 375) | 5, clip and strap | [clip.svg](clip.svg) |
| How-to steps | `#how .st:nth-child(1)::before` (152, 378) | Step 1, clip on | [clip.svg](clip.svg) |
| How-to steps | `#how .st:nth-child(2)::before` (152, 379) | Step 2, lean to the side | [side-sleep.svg](side-sleep.svg) |
| How-to steps | `#how .st:nth-child(3)::before` (152, 380) | Step 3, pack away | [carry-bag.svg](carry-bag.svg) |
| How-to video controls | `#howto .hc .mute svg` (397, 399, 401), JavaScript `OFF` (618) | Muted speaker | [sound-off.svg](sound-off.svg) |
| How-to video controls | JavaScript `ON` (618–622) | Speaker with sound waves | [sound-on.svg](sound-on.svg) |
| Multi-use grid | `#uses .u:nth-child(1) .ic svg` (413) | Plane | [plane.svg](plane.svg) |
| Multi-use grid | `#uses .u:nth-child(2) .ic svg` (414) | Bed, side sleeping | [side-sleep.svg](side-sleep.svg) |
| Multi-use grid | `#uses .u:nth-child(3) .ic svg` (415) | Armchair, headrest | [headrest.svg](headrest.svg) |
| Multi-use grid | `#uses .u:nth-child(4) .ic svg` (416) | Person, chest support | [chest-support.svg](chest-support.svg) |
| Multi-use grid | `#uses .u:nth-child(5) .ic svg` (417) | Laptop, desk nap | [desk-nap.svg](desk-nap.svg) |
| Multi-use grid | `#uses .u.ico .ph > svg` (418) | Spine, lower back or armrest | [lower-back.svg](lower-back.svg) |
| Review summary | `#reviews .avg .stars` (436) | Five stars | [star.svg](star.svg), five copies |
| Review breakdown | `#reviews .bar` (438–442) | Star after each rating number | [star.svg](star.svg), one per row |
| Review cards | `#reviews .rm .stars` (445) | Five stars per card, six cards | [star.svg](star.svg), five per card |
| Trust stack / guarantee | `#trust .gt > div:nth-child(1) svg` (465) | Shield with tick | [shield.svg](shield.svg) |
| Trust stack | `#trust .gt > div:nth-child(2) svg` (466) | Padlock | [lock.svg](lock.svg) |
| Trust stack / shipping | `#trust .gt > div:nth-child(3) svg` (467) | Truck | [truck.svg](truck.svg) |
| Trust stack | `#trust .gt > div:nth-child(4) svg` (468) | Chat bubble | [chat.svg](chat.svg) |
| Comparison | `#compare .cmp .y` (479–484) | Tick, seven cells | [check.svg](check.svg) |
| Comparison | `#compare .cmp .x` (479–484) | Cross, seven cells | [cross.svg](cross.svg) |
| Comparison | `#compare .cmp .m` (479–484) | Tilde, four cells | [partial.svg](partial.svg) |
| FAQ | `#faq details:not([open]) summary::after` (263, 494–501) | Plus | [plus.svg](plus.svg) |
| FAQ | `#faq details[open] summary::after` (264, 494) | Minus | [minus.svg](minus.svg) |
| Floating contact | `a.wa > svg` (516) | Phone in chat bubble | [whatsapp.svg](whatsapp.svg) |
| Video lightbox | `#lbx` (522) | Multiplication sign as close button | [cross.svg](cross.svg) |

The page also has text punctuation, prices, photo counters, masked buyer names and bracketed draft placeholders. These carry text or data. No emoji appear in the current page.

## Icons for topics with text labels

These areas contain relevant text but have no existing icon. The following files provide icons for those labels.

| Section | Selector or source line | Topic | File |
|---|---|---|---|
| Shipping | `.top` (290), `#builder .note` (333), `#final p` (510) | Free shipping in Malaysia | [truck.svg](truck.svg) |
| Guarantee | `#builder .note` (333), `#trust .br` (470) | Replacement policy and optional draft trial | [shield.svg](shield.svg) |
| Local brand | `#people .cnt > div:nth-child(3)` (429), `#trust .nb > div:nth-child(4)` (462) | Malaysian brand | [malaysia.svg](malaysia.svg) |
| Social proof | `#people .cnt > div:nth-child(2)` (429), `#trust .nb > div:nth-child(2)` (460) | Average stars | [star.svg](star.svg) |
| Video use chips | `#howto .chips span` (398, 400, 402) | Plane or economy seat | [plane.svg](plane.svg) |
| Video use chips | Same selector | Car | [car.svg](car.svg) |
| Video use chips | Same selector | Seated rest, no head drop | [neck-support.svg](neck-support.svg) |
| Video use chips | Same selector | Desk, desk nap | [desk-nap.svg](desk-nap.svg) |
| Video use chips | Same selector | Headrest | [headrest.svg](headrest.svg) |
| Video use chips | Same selector | Side sleep | [side-sleep.svg](side-sleep.svg) |
| Video use chips | Same selector | Chest support | [chest-support.svg](chest-support.svg) |
| FAQ | `#faq details:nth-of-type(3) summary` (496) | Washable cover | [wash.svg](wash.svg) |
| FAQ | `#faq details:nth-of-type(4) summary` (497) | Carry-on packing | [carry-bag.svg](carry-bag.svg) |
| FAQ | `#faq details:nth-of-type(5) summary` (498) | Foam firmness | [foam.svg](foam.svg) |
| FAQ | `#faq details:nth-of-type(6) summary` (499) | Shipping | [truck.svg](truck.svg) |
| FAQ | `#faq details:nth-of-type(7) summary` (500) | Return and replacement | [return.svg](return.svg) |

## Integration

Inline SVGs inherit the surrounding text color through `currentColor`. Use `#101350` on light surfaces and white on navy badges. The optional `acc` class identifies one coral accent fill per icon.

For comparison states, keep the existing green, red and neutral text colors. For rating stars, set the stroke and `.acc` fill to the existing star color if the gold palette is required.

For CSS-generated icons, use SVG masks or inline markup to preserve the desired foreground color. Keep the existing control labels, selected states and touch targets. Preserve visible step numbers and matching anatomy numbers when adding the corresponding icons. The anatomy labels must continue to match any number embedded in the product image.
