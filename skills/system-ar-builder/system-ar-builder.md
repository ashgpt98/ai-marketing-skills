---
name: "system-ar-builder"
description: Turn a construction/waterproofing system PDF (section illustration + numbered product legend) into a ready-to-host Web AR pack with 3D layers and tappable product numbers.
---

# System AR Builder

Input: a PDF of a construction or waterproofing system. It has a section illustration (2D or 3D) with numbered callouts and a legend that names the product for each number.
Output: a zip named `<slug>-ar.zip`. Upload it to Netlify (or any HTTPS host) and scan the card with a phone. The 3D section rises off the card, with yellow numbers on every layer. Tapping a number shows its product name, and there are drag/pinch gestures and an exploded view.

The 3D model is **not** modelled by hand. A fixed engine page (`system-ar-engine.html`) builds it from a short description file, `system.json`. Your job is to read the PDF correctly and write that file.

## Step 0: Find the engine

Find `system-ar-engine.html`. Look first in the project files (try `/mnt/project/`, `/mnt/user-data/uploads/`), then run `find / -name "system-ar-engine.html" 2>/dev/null | head`. Never rewrite or edit the engine. Copy it as it is. If it can't be found, ask the user to add it to the project files or attach it, then stop.

## Step 1: Read the PDF

```bash
mkdir -p work && pdftoppm -r 110 -png "<pdf>" work/page      # one PNG per page
pdftotext -layout "<pdf>" work/text.txt                      # exact legend wording
```
If pdftoppm is missing, use PyMuPDF (`pip install pymupdf`): `page.get_pixmap(dpi=110).save(...)`.
Look at the page images yourself. Use `text.txt` for exact spelling.

Collect:
- **Title**: the system name, e.g. "Infinity Swimming Pool". Drop words like "system" only if the result is still clear.
- **Brand line**: e.g. "BrandX · Waterproofing system".
- **Every numbered legend entry**: number + full product name, exactly as printed. Do not fix spelling. List anything that looks like a typo in your final reply instead.
- **Legend groups** (e.g. "Below Foundation and Internal Side", "External Side").
- **The colour of each layer** in the illustration, as a hex value (sample it from the image).

## Step 2: Pick the structure type

| type | use for |
|---|---|
| `pool` | swimming pools (adds water, coping, ladder, loungers) |
| `tank` | water tanks, sumps, reservoirs, STP/ETP tanks (water, no deck furniture) |
| `basement` | basements, retaining walls, lift pits, below-ground structures with external waterproofing |
| `roof` | terraces, roofs, podiums, balconies, sunken slabs (slab + parapet upturn on a building) |
| `wetarea` | bathrooms, toilets, kitchens, utility areas (floor + two walls on an upper floor) |
| `wall` | a single wall section: external facade, plaster/render systems, internal wall dampness, partition |
| `slab` | anything that is just a flat stack of layers with no walls (fallback) |

Pick the closest. Use `slab` only when nothing else fits.

## Step 3: Give every numbered item a role and side

**Layer roles** are stacked sheets and coats, built as real layers:
`membrane` (sheet: HDPE, APP/SBS bitumen, PVC/TPO, self-adhesive), `coating` (liquid-applied: PU, acrylic, cementitious, flexible cementitious coat, acrylic coat, crystalline slurry), `primer`, `mesh` (glass fibre mesh, fabric, reinforcement cloth), `screed` (protection/sloping screed, PCC topping; floor only), `adhesive` (tile adhesive, bonding coat, sheet adhesive), `tile` (tiles, stone, pavers, glass mosaic), `board` (protection board), `drainage` (dimple/drainage sheet), `insulation` (XPS/EPS/PUF), `plaster`, `paint` (topcoat, paint), `geotextile`, `ballast` (gravel ballast; floor only), `concrete` (an extra concrete layer *above* the structure, e.g. a topping).

**Detail roles** are built as small features at the right spot:
`structure` (the main RCC slab/raft/walls, including concrete "with admixture"), `joint` (construction joint, waterbar, swellable strip, swellable bar), `fillet` (angle fillet, cove), `collar` (pipe collar, puddle flange through the slab), `penetration` (anything around a pipe through a wall: epoxy bonding agent, non-shrink grout, non-shrink grout, sealant around pipe; each one becomes a ring), `tape` (joint/seam/DS/SS/butyl tape; set `side` to the side of the membrane it belongs to), `strip` (termination bar/strip), `sealant` (sealant at a termination/upturn top), `grout` (tile grout), `coping` (coping stone), `drain` (floor trap, rainwater outlet, khurrah), `other` (anything else; add `"on": <n>` to place it next to item n).

**Sides:**
- `internal`: the wet/working side: top of the slab and inside faces of walls (pool interior, terrace top, bathroom floor/walls, inside of a basement).
- `external`: the outer face of walls (backfill side of a basement or pool, the outside of a tank wall). For type `wall`, whichever face the system treats.
- `under`: below the slab/raft (pre-applied membranes like pre-applied membranes, blinding-level layers).

**Order matters.** List layers of each side in build order, starting at the concrete and moving outward:
- internal: from the concrete toward the finish (primer → membrane → … → tile)
- external: from the wall face outward (adhesive → membrane → protection board)
- under: from the slab underside downward

Detail items can go anywhere in the list. Keep the legend numbers as given. The `items` array can follow legend order; the engine sorts layers by the order in which they appear *per side*, so make sure layers of the same side appear in build order.

## Step 4: Write `system.json`

```json
{
  "id": "infinity-pool",
  "version": 1,
  "title": "Infinity Pool",
  "brand": "BrandX · Waterproofing system",
  "type": "pool",
  "groups": { "internal": "Below foundation & internal side", "external": "External side" },
  "items": [
    { "n": 1,  "name": "BrandX Pre-bond – Fully Bonded HDPE Membrane", "role": "membrane", "side": "under", "color": "#eceee9" },
    { "n": 2,  "name": "BrandX Pre-bond DS Tape", "role": "tape", "side": "under" },
    { "n": 4,  "name": "Concrete with BrandX Waterproofing Admix", "role": "structure" },
    { "n": 7,  "name": "BrandX Flex Coat (First Coat)", "role": "coating", "side": "internal", "color": "#a3a9ad" },
    { "n": 15, "name": "Glass Tile", "role": "tile", "side": "internal", "color": "#2f8fc0" },
    { "n": 19, "name": "BrandX SBS Membrane XL", "role": "membrane", "side": "external", "color": "#2ba04a" }
  ]
}
```
Fields:
- `id`: a lowercase slug.
- `version`: raise it whenever the trigger image changes. Phones cache the prepared scan card by id + version.
- `groups.internal` / `groups.external`: the legend's group headings. They label the tap bubble.
- Optional per item: `"thickness": <mm>` (only when the PDF states it; the engine exaggerates it for visibility), `"where": "floor" | "wall" | "both"` (override where an internal layer appears), `"on": <n>` (for `other`).

Validate before packaging:

```python
import json, sys
LAYERS={'membrane','coating','primer','mesh','screed','adhesive','tile','board','drainage','insulation','plaster','paint','geotextile','ballast','concrete'}
DETAILS={'structure','joint','fillet','collar','penetration','tape','strip','sealant','grout','coping','drain','other'}
TYPES={'pool','tank','basement','roof','wetarea','wall','slab'}
s=json.load(open(sys.argv[1])); errs=[]
if s.get('type') not in TYPES: errs.append(f"type must be one of {sorted(TYPES)}")
for k in ('id','title','items'):
    if not s.get(k): errs.append(f"missing {k}")
ns=[i.get('n') for i in s['items']]
if len(ns)!=len(set(ns)): errs.append("duplicate numbers")
for i in s['items']:
    r=i.get('role')
    if r not in LAYERS|DETAILS: errs.append(f"{i.get('n')}: unknown role {r}")
    if r in LAYERS and i.get('side') not in ('internal','external','under'): errs.append(f"{i.get('n')}: layer needs side internal/external/under")
    if 'color' in i and not (isinstance(i['color'],str) and i['color'].startswith('#') and len(i['color'])==7): errs.append(f"{i.get('n')}: color must be #rrggbb")
    if not i.get('name'): errs.append(f"{i.get('n')}: missing name")
if not any(i['role'] in LAYERS for i in s['items']): errs.append("no layers at all")
print("OK" if not errs else "\n".join(errs))
```
Every legend number must appear exactly once.

## Step 5: Make the trigger image (the scan card)

Crop the **illustration only** from the page render at higher resolution (≈200 dpi). Leave out the legend panel, title bars, logos and big empty margins. Keep the numbered callouts if they sit on the illustration.
```python
from PIL import Image
im = Image.open("work/page-1.png").convert("RGB")      # re-render at -r 200 first
box = (x0, y0, x1, y1)                                  # pick by looking at the image
t = im.crop(box); s = 1600 / max(t.size)
t.resize((round(t.width*s), round(t.height*s)), Image.LANCZOS).save("pack/trigger.jpg", quality=88)
```
Good triggers have lots of detail and contrast. If the crop is mostly flat colour (plain background), crop tighter. If the PDF has no usable illustration, tell the user that scanning will be unreliable.

## Step 6: Printable cards

```python
from PIL import Image, ImageDraw, ImageFont
DPI=300; mm=lambda v: round(v/25.4*DPI)
img=Image.open('pack/trigger.jpg'); cw=mm(100); ih=round(cw*img.height/img.width); ch=ih+mm(9)
def F(sz,b=False):
    try: return ImageFont.truetype('/usr/share/fonts/truetype/dejavu/DejaVuSans%s.ttf'%('-Bold' if b else ''), sz)
    except Exception: return ImageFont.load_default()
c=Image.new('RGB',(cw,ch),'white'); c.paste(img.resize((cw,ih),Image.LANCZOS),(0,0)); d=ImageDraw.Draw(c)
d.rectangle([0,ih,cw,ch],fill=(10,18,36)); d.rectangle([mm(4),ih+mm(3),mm(7),ih+mm(6)],fill=(242,194,48))
d.text((mm(9),ih+mm(2.7)),TITLE.upper()+' · AR',font=F(mm(2.5),True),fill='white')
t='Open the AR link, then point your camera at this card'; f=F(mm(1.75)); d.text((cw-mm(4)-d.textlength(t,font=f),ih+mm(3.3)),t,font=f,fill=(159,176,204))
c.save('pack/print/card.png',dpi=(DPI,DPI))
A4=Image.new('RGB',(mm(210),mm(297)),'white'); cols=2; rows=max(1,(mm(297)-mm(20))//(ch+mm(6)))
gx=(mm(210)-cols*cw)//3; gy=(mm(297)-rows*ch)//(rows+1)
for r in range(rows):
    for k in range(cols): A4.paste(c,(gx+k*(cw+gx), gy+r*(ch+gy)))
A4.save('pack/print/cards-A4.pdf',resolution=DPI)
```
Shorten the title if the strip text overlaps.

## Step 7: Package

```
<slug>-ar/
  index.html        ← exact copy of system-ar-engine.html
  system.json
  trigger.jpg
  print/card.png, print/cards-A4.pdf
  README.txt        ← the hosting steps below, as plain text (pack-README.txt in the project files, if present)
```
Zip the folder as `<slug>-ar.zip` and give it to the user as a downloadable file.

## Step 8: Reply

Keep it short:
1. A table of what you mapped: number, product, role, side. This lets the user catch a wrong mapping.
2. Any legend text that looks like a typo (left unchanged).
3. Hosting steps:
   - Unzip. Go to app.netlify.com/drop and drag the `<slug>-ar` folder onto the page. To update an existing site instead: open it in Netlify → **Deploys** → drag the folder onto the drop box at the bottom.
   - Open the link on a phone in Safari/Chrome → **Start AR** → point at the card (printed, or **Show trigger card** on a laptop).
   - The first scan on each phone takes a few seconds while the card is prepared. After that it's instant.
   - Add `?preview` to the link to check the 3D model on a laptop without a camera.

## Fixes the user may ask for

- **Wrong layer order, side or role:** edit `system.json` and re-zip.
- **Colours:** change `color` on the item.
- **Card won't scan:** re-crop `trigger.jpg` tighter or with more detail, then bump `version`.
- **Different structure look:** change `type`. Advanced: `"dims": {"hw": 3, "H": 2}` overrides the preset size: half-width `hw`, wall height `H`, `back`, `zc`, `slabT`, `wallT` (metres).
