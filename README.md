# Image prompts: launch-film opening and site graphics

Two sets of images for the image model:

- **Part A**: 16 stills for the home-page opening. The site cuts them into a 14-second launch film in code
  (smash cuts, radial-blur zooms, porthole frames, serif titles that swap one word at a time, film grain).
  The model only has to deliver the stills; it must not add text, blur, frames or grain itself.
- **Part B**: graphics for the rest of the site.

## How to run it

1. Attach every file in `references/` to the conversation and say: "These are the real object. Match its
   shapes, proportions and colours exactly. Do not redesign it."
2. Paste the **Master style** block, then one shot prompt. Generate one image per message.
3. From the second shot on, also attach the last image you accepted and add: "Same object, same set, same
   light as the attached frame. Change only the camera and what this prompt describes."
4. Save into `output/` under the exact file name given. PNG, sRGB, no compression artefacts.
5. Reject any image where the carving differs from the references (see "The object" below), where text or a
   logo appears that is not in the references, or where a hand has the wrong number of fingers.

## The object (use these words in every prompt that shows it)

> A small hand-carved basswood cactus, about 9 cm tall. It has ONE large upright paddle-shaped cactus pad with a
> flat front and softly rounded edges, and ONE smaller oval pad growing from its upper left shoulder. A white
> five-petal flower with a small yellow centre sits on top, tilted slightly forward; the petals show small
> knife facets. The cactus stands in a short round tapered flowerpot with a thick rim. Painted version: matte
> emerald green pads with small hand-dotted black spots, white flower, yellow centre, dusty mauve-brown pot.
> It is carved from a single slim square stick of pale basswood about 2.5 × 2.5 × 14 cm.

The pencil stage is a column of stacked rounded pad outlines drawn in soft graphite on the front face of the
stick, with two straight horizontal lines near the bottom marking the pot
(`references/project-pencil-outline-portrait-1036.png`). The early block stage is the same stick cut into a
stack of square-edged sections, no curves yet (`references/project-early-block-portrait-512.png`).

## Master style (paste before every Part A prompt)

> Still frame from a high-end cinematic product launch film. Photorealistic, shot on a large-format cinema
> camera with macro and 85 mm prime lenses, very shallow depth of field, precise controlled studio lighting:
> one large soft key from the upper left, a thin hard rim light from behind, deep clean shadows. Restrained
> premium palette only: warm cream (#f3ecdf), true black, pale basswood, graphite grey, cognac leather; the only
> saturated colours allowed are those of the painted carving. The set is EITHER a seamless matte cream paper
> sweep OR a matte black surface with a black background, as the shot says. Composition is minimal and exact:
> one subject, nothing else on the set unless named. The film is a serious, calm announcement; the object is
> the protagonist. Landscape 16:9, 3840 × 2160, with the subject inside the central 40% of the width so the
> frame can be cropped to portrait 9:16. No people's faces, no text, no captions, no logos other than the one
> embossed on the leather case in the reference, no watermark, no borders, no motion blur, no added film grain.

## Part A: the opening (in film order)

| # | File | Set | Prompt |
|---|---|---|---|
| A01 | `a01-grain-macro.png` | black | Extreme macro of the end grain and one sharp sawn corner of a pale basswood stick, raking light across the fibres, the rest falling into black. Abstract; the object is not yet recognisable. |
| A02 | `a02-blank-hero.png` | black | The plain, unmarked basswood stick standing perfectly upright in the centre, seen straight on, lit like a monolith. Long soft reflection on the black surface. |
| A03 | `a03-blank-top.png` | cream | The same unmarked stick lying on the cream sweep, seen from directly above, perfectly vertical in frame, one crisp shadow to the right. |
| A04 | `a04-pencil-tip.png` | cream | Extreme macro: the sharpened tip of a graphite pencil touching the wood, the first curved line of a pad outline just begun, graphite dust visible. Only the pencil tip and wood are in frame. |
| A05 | `a05-pencil-outline.png` | cream | The stick lying flat, seen from directly above: the full pencil plan drawn on its face exactly as in the pencil reference (stacked rounded pad outlines, two horizontal pot lines). Pencil lying parallel beside it. |
| A06 | `a06-outline-raking.png` | black | The marked stick standing upright at a three-quarter angle, raking side light so the graphite lines shine silver against the pale wood. |
| A07 | `a07-knife-edge.png` | black | Extreme macro of a 9 mm snap-off utility knife blade edge, a single line of light running along the steel, pale wood out of focus behind it. |
| A08 | `a08-first-cut.png` | black | Macro: the blade entering the corner of the stick, one curled shaving lifting off the cut and catching the rim light. A gloved thumb in a pale protective glove is partly visible at the frame edge, nothing more of the hand. |
| A09 | `a09-chips-falling.png` | black | The stick upright; six flat wood chips and curled shavings frozen in mid-air around it, sharp, lit from behind like sparks. |
| A10 | `a10-early-block.png` | cream | The early block stage standing upright, straight on: the stick cut into a stack of square-edged sections exactly as in the early-block reference. Flat chips scattered at the base. |
| A11 | `a11-early-block-orbit.png` | black | The same early block from a low three-quarter angle, hard rim light tracing every square edge. |
| A12 | `a12-flower-macro.png` | black | Extreme macro of the finished white five-petal flower with its yellow centre, knife facets on the petals clearly visible, green pad soft behind. |
| A13 | `a13-dots-macro.png` | cream | Extreme macro across the green pad: matte paint, hand-placed black dots, the curve of the small pad meeting the large one. |
| A14 | `a14-finished-front.png` | cream | The finished painted cactus, straight on, centred, small in frame with generous cream space around it, soft contact shadow. Match the painted-front reference exactly. |
| A15 | `a15-finished-three-quarter.png` | black | The finished painted cactus at the three-quarter angle of the three-quarter reference, lit as a hero object, faint reflection on the black surface. |
| A16 | `a16-kit-and-cactus.png` | cream | Final frame: the finished cactus standing beside the closed cognac leather tool case from the reference (embossed logo as in the reference, brass-coloured zip), the knife resting on the case, the marked stick from A05 lying in front. Seen from slightly above. |

Also needed for the porthole frames (the site masks them into circles):

| File | Prompt |
|---|---|
| `a20-porthole-grain.png` | Square 2048 × 2048, black set. Looking straight down the length of the basswood stick so the square end fills the centre of the frame, grain rings sharp, edges falling to black. Subject centred. |
| `a21-porthole-flower.png` | Square 2048 × 2048, black set. The finished flower seen from directly above, perfectly centred, petals radiating symmetrically, pad and pot out of focus below. |

## Part B: site graphics

These are illustrations and backdrops. They are never used where the site shows what the buyer receives:
the kit contents, the retail box, the natural-wood course result, Asaf himself and his gallery stay real
photographs (`docs/SHOT-LIST.md`).

Use the Master style, replacing its last sentence's size with the size given per item.

| # | File | Size | Prompt |
|---|---|---|---|
| B01 | `b01-hero-backdrop.png` | 3840 × 2160 | Cream set, no object: the empty cream paper sweep with a soft pool of light left of centre and a gentle shadow gradient to the right. Used behind the hero photo. |
| B02 | `b02-bench-dark.png` | 3840 × 2160 | Black set: an empty matte black work surface with a few pale shavings in the lower right corner only, large empty area for text on the left. |
| B03 | `b03-shavings-band.png` | 3840 × 1200 | Cream set, top-down: a loose horizontal drift of curled basswood shavings and flat chips across the lower third, upper two thirds empty cream. Section divider. |
| B04 | `b04-shavings-cutout.png` | 2048 × 2048, transparent background | Ten separate curled basswood shavings and six flat chips, evenly spaced, not touching, top-down, neutral soft light, no shadows. Used as particles. |
| B05 | `b05-wood-texture.png` | 2048 × 2048, seamless tile | Flat scan-like photograph of a planed basswood surface, fine straight grain running vertically, even light, tileable on all four edges. |
| B06 | `b06-leather-texture.png` | 2048 × 2048, seamless tile | Flat scan-like photograph of cognac vegetable-tanned leather matching the case reference, fine pores, even light, tileable. |
| B07 | `b07-paper-texture.png` | 2048 × 2048, seamless tile | Flat scan of warm cream uncoated paper, subtle fibres, very low contrast, tileable. |
| B08 | `b08-social-share.png` | 2400 × 1260 | Cream set: the finished painted cactus on the right third, straight on, large clean empty cream area on the left two thirds for a headline added later. |
| B09 | `b09-email-header.png` | 1200 × 400 | Cream set: the marked stick from A05 lying horizontally across the frame, slightly below centre, soft shadow. |
| B10 | `b10-not-found.png` | 1600 × 1200 | Cream set: a single curled basswood shaving alone in the centre of an otherwise empty frame. Used on the "page not found" page. |
| B11 | `b11-waitlist.png` | 1600 × 1200 | Black set: three unmarked basswood sticks standing in a row, evenly spaced, the middle one lit, the others in half shadow. |
| B12 | `b12-guide-cover.png` | 1600 × 2000 | Cream set, top-down: the marked stick, a pencil and a short steel ruler laid out parallel with exact equal spacing. |

Lesson covers (16:9, 1920 × 1080, cream set unless noted). One still per lesson, shown on the lesson list
until real lesson footage exists; the site labels them as illustrations.

| File | Lesson | Prompt |
|---|---|---|
| `l01.png` | Welcome to Wood Carving | The unmarked stick and the finished painted cactus standing side by side, same scale. |
| `l02.png` | Thinking Like a Carver | Top-down: a tidy cleared work surface with a cutting mat, the protective glove laid flat and the closed knife beside it. |
| `l03.png` | Get to Know Your Kit | The closed cognac leather case from the reference, three-quarter view, zip half open, nothing visible inside. |
| `l04.png` | Your First Cuts | Black set. Macro of a practice stick with four clean shallow cuts along one corner, one shaving beside it. |
| `l05.png` | Plan a Shape in Three Dimensions | The stick seen at a corner so two faces show: the pencil plan on the front face and a narrower side-view outline on the adjacent face. |
| `l06.png` | Mark the Boundaries | Macro of the two horizontal pot lines on the stick, a shallow knife stop cut started along the upper one. |
| `l07.png` | Reveal the Cactus | The early block stage from A10, three-quarter view. |
| `l08.png` | Shape the Pot and Pads | Macro of the pot rim and the base of the large pad in bare wood, edges just beginning to round, fine shavings around. |
| `l09.png` | Carve the Flower | Black set. Macro of the flower in bare unpainted wood, five petals separated, knife facets visible. |
| `l10.png` | Sand and Finish | A small folded piece of fine sandpaper beside the bare-wood flower and pad, wood dust on the cream surface. |
| `l11.png` | Plan Your Next Carving | A second unmarked stick with a pencil resting across it, the finished cactus out of focus behind. |
