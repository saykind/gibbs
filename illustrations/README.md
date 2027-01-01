# Illustration prompts

Prompts for a GenAI image tool. They produce the pictures in `src/01-commands/figures/`.
There is one file per command (`NN-name.md`, same number and name as the manual page).
Everything the pictures share lives here, in the **base prompt**, so that each command
file only has to describe its own scene.

## How to make a picture

1. Attach the reference images (below) to the image tool.
2. Paste the **base prompt** from this file.
3. Paste the **scene block** from the command file, right after it.
4. Check the result against the checklist below and the one in the command file.
5. Approved? Save it as `src/01-commands/figures/NN-name.png`, shrink it with
   `.venv/bin/doc-quarto figures <path>`, and add it to the page:
   `![caption describing the gesture](figures/NN-name.png){width=80%}`, plus a short
   "Hand signal: …" bullet.
6. Close but not right? Use the fix pass at the bottom instead of starting over.

**Reference images** (the same for every command unless the command file says otherwise):

| # | File | Used for |
|---|------|----------|
| 1 | `src/01-commands/figures/01-come.png` | Art style, character design and layout. Its eye colors are swapped, so the base prompt tells the tool to ignore them |
| 2 | `photos/gibbs-2.jpg` | Gibbs' face: the ice-blue and brown eyes |
| 3 | `photos/owner.jpg` | The handler's face, haircut and clothes |

`photos/` is personal reference material and is git-ignored. Only finished art is committed.

## Base prompt (paste first, unchanged)

````text
Attached images: image 1 is an approved cartoon of my dog Gibbs and the handler; it defines the exact art style, character design and left-right layout I want. IGNORE the eye colors in image 1 (they are wrong there) and follow the eye rules below. The other attached images are photos of Gibbs' face and of the handler: use them only to check details, and do NOT copy their backgrounds or lighting. Draw a NEW picture of the scene described at the end, in the same style as image 1.

STYLE: a simple, clean, friendly American-cartoon illustration with light anime influence, like a spot illustration in a modern picture book. Minimal detail: reduce every character to a few bold, clear shapes. Confident, uniform-weight dark outlines, flat color fills with at most ONE flat shadow tone per color and one tiny highlight shape, no gradients, no textures, no fur strands, no realistic anatomy detail, no photorealism. Expressive, slightly exaggerated faces and body language; large glossy anime-style eyes with a single crisp highlight. BACKGROUND: completely plain, empty, pure white (#FFFFFF). No scenery, no ground plane, no sky, no horizon, no trees, no grass, no frame. Only a small, soft, pale gray-blue oval shadow directly under each character's feet or body so they do not float. Props and effect marks (treat, motion lines, direction arrows, speech bubbles) appear only when the scene asks for them, and are drawn as simple flat shapes. A speech bubble is a simple rounded white bubble with the same dark outline, a small tail pointing at the speaker, and one word in bold, rounded, hand-lettered cartoon capitals. Friendly, instructional mood: this is a picture in a dog-training manual.

PALETTE (use only these hues and their single shadow/highlight variants): outline neutral near-black #16161A (no blue tint); Gibbs' coat TRUE NEUTRAL BLACK #121214 with a small neutral dark-gray highlight #3A3A3F (never navy, blue, purple or slate); collar mint #8FD3C8 with dark teal pattern #2E6F6A; warm cream #F3E9D2 and olive #8A9A73 for the hoodie; denim blue-gray #6F86A6 for trousers; skin warm light tan #E2B48C with shadow #C48E69; accent orange #F2A65A (treat, direction arrows, motion marks); ground shadow pale gray-blue #DDE3EA.

CHARACTERS:
Gibbs, the dog (the star of every picture): a young adult, lean, athletic, medium-large black Labrador-mix with long legs, a broad head, a black nose, and a slightly graying muzzle and chin. Ears medium-sized, soft and floppy, folded over at the tips. Short, smooth coat drawn in solid neutral black; it must look black, not gray, navy or blue. Small white-gray patch of fur on the middle of his chest. HETEROCHROMIA, his signature feature, must be correct: his dog's-left eye is pale ICE BLUE and his dog's-right eye is warm DARK BROWN (when he faces the viewer, the blue eye is on the viewer's right and the brown eye on the viewer's left). Never draw both eyes the same color. EYE-SIDE RULE: when Gibbs is seen from the side with his head turned toward the viewer, work out which eye is nearer to the viewer. If he faces the RIGHT side of the picture, the nearer eye is his RIGHT eye and must be DARK BROWN, and the farther eye is his LEFT eye and must be ICE BLUE. If he faces the LEFT side of the picture, the nearer eye is his LEFT eye and must be ICE BLUE, and the farther eye is his RIGHT eye and must be DARK BROWN. He always wears a woven mint-green collar with a dark teal chain-link pattern, a black plastic quick-release buckle at the front, a small silver ring, and a small round black tag with a white paw print. He wears NO leash unless the scene asks for one. Tail thick at the base and tapering like a Labrador's.
The handler: an adult man in his thirties, average-to-slim build, calm and kind. Short dark-brown hair, closely faded on the sides and a little longer on top, clean-shaven, warm light-tan skin, straight dark eyebrows. He wears a color-blocked fleece zip-up hoodie (cream upper body and hood, olive-green middle band, black chest pocket and black lower pockets, black sleeve cuffs), a teal-mint t-shirt, denim blue-gray jogger pants, and plain dark sneakers. Drawn in the same simplified cartoon style as Gibbs, not as a photo likeness. Gibbs' shoulder height, when he stands, reaches roughly the handler's mid-thigh, so Gibbs is drawn large.

LAYOUT (every picture): wide side-on view with the handler on the RIGHT side of the picture and Gibbs on the LEFT, both fully in frame. The handler stands upright and turned toward the viewer in a three-quarter FRONT view (his chest and both shoulders are visible; it is NOT a profile), with his face turned toward Gibbs (looking left). Because he faces the viewer, his RIGHT arm appears on the viewer's LEFT side of his body, the side nearest Gibbs. EVERY hand signal uses his RIGHT arm. His other arm (his LEFT arm, on the viewer's right) hangs relaxed by his side. Unless the scene says otherwise, Gibbs faces RIGHT toward the handler (his head at the right end of his body, his tail at the left end), so his nearer eye is his RIGHT eye, DARK BROWN, and his farther eye is ICE BLUE. The speech bubble sits above the handler's head, slightly to the right and fully inside the picture, with its tail pointing at his mouth.

ALWAYS AVOID: any text other than the single word in the speech bubble; captions, logos, watermarks; photorealism, 3D render, painterly or watercolor texture, heavy gradients, lens blur; extra or missing limbs or fingers (a hand has four fingers and a thumb); both of Gibbs' eyes the same color; Gibbs' eye colors swapped; a different collar or no collar on Gibbs; a blue, navy or gray coat on Gibbs; a leash or a treat unless the scene asks for one; the handler's LEFT arm used for a signal; a tiny dog next to a giant man; a different hairstyle than specified; other people, other dogs, or cars; any background, scenery, ground texture, grass, sky, trees, gradient or vignette; fine detail such as individual fur strands or fabric wrinkles.

OUTPUT: 3:2 landscape, 2400 x 1600 px, characters large, plain pure-white background.
````

## Checklist (every picture)

- [ ] Handler on the RIGHT, Gibbs on the LEFT, and it is the handler's RIGHT arm (on the viewer's left side of his body) making the signal
- [ ] Gibbs' nearer eye is correct for the way he faces (facing right: nearer eye DARK BROWN, farther ICE BLUE)
- [ ] Gibbs' coat is neutral black, with the mint collar and no leash
- [ ] The speech bubble says exactly the command word; no other text
- [ ] Plain white background; same line weight, palette and faces as `01-come.png`

The tool often gets these wrong, so check them first: swapped eyes, Gibbs facing away from the
handler, the wrong arm, and arrow directions.

## Fix pass

When a picture is almost right, attach only that picture and paste this, filling in the changes:

````text
Image 1 is a cartoon I like. Keep EVERYTHING exactly the same (art style, colors, both characters, poses, clothes, collar, Gibbs' eyes, the speech bubble and its word, the white background, the layout and the picture size) and change ONLY this: <describe each change precisely, naming what it looks like now and what it must look like instead>. Do not change anything else: no new objects, no other text, plain pure-white background.
````

## Conventions worth knowing

- **Left and right.** "Right arm" and "his left shoulder" always mean the character's own
  side. The handler faces the viewer, so his right arm is on the viewer's left. Arrows that
  must be clockwise for the handler are counterclockwise on the page. Arrows drawn on the
  ground are described as seen from above (clockwise from above: the front edge of the
  ring moves right to left).
- **Gibbs' eyes.** When he faces right, the nearer eye is his right eye (brown). When he
  lies on his left side, the lower eye is ice blue (see roll).
- **Assumed gestures.** Spin, paw and back were drawn from a guess or a short page note.
  If the real signal differs, fix the scene and the page together.
