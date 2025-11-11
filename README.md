# 🍌 Best Google nanoBanana Prompts

A carefully curated catalog of high-impact **Google nanoBanana** prompts focused on photorealistic portrait editing, cinematic compositions, and imaginative stylization. Use this repository to grab field-tested instructions that respect reference faces while unlocking bold new aesthetics.

---

## 📁 Repository structure

```text
.
├── prompts/
│   ├── photo-editing.md
│   ├── stylized-transformations.md
│   └── technique-reference.md
├── examples/
│   └── editing-workflows.md
├── CONTRIBUTING.md
└── LICENSE
```

- `prompts/` – The canonical prompt library, organized by use case.
- `examples/` – Applied walkthroughs that show how to stage nanoBanana runs with these prompts.
- `CONTRIBUTING.md` – Contribution rules specific to Google nanoBanana prompt submissions.
- `LICENSE` – MIT License.

---

## 🚀 Getting started

1. **Clone the repo**
   ```bash
   git clone https://github.com/<your-username>/Best-NanoBanana-Prompts.git
   cd Best-NanoBanana-Prompts
   ```
2. **Pick a category**
   Open the relevant file in `prompts/` and copy the prompt block you need.
3. **Run in nanoBanana**
   Paste the prompt into your Google nanoBanana interface (web UI, app, or API client) and supply the referenced image if required.
4. **Fine-tune**
   Adjust lighting, styling notes, or camera metadata to suit your exact creative direction while keeping the core facial-fidelity constraints intact.

---

## 🧠 Prompt formatting

Every prompt is documented with:

- **Category** – The creative domain or workflow stage.
- **Difficulty** – Effort to achieve the desired result.
- **Goal** – What the prompt accomplishes.
- **Prompt** – The exact text or JSON/YAML payload to send to Google nanoBanana.

---

## 🎨 Prompt catalog

### Photo Editing & Cinematic Portrait Prompts

High-fidelity edit prompts that preserve the subject's original facial characteristics while transforming the environment, styling, or presentation.

#### Floating Cards Illusion
**Category:** photo editing  
**Difficulty:** advanced  
**Goal:** Transform a seated portrait into a magical tableau with floating playing cards while keeping the subject's face intact.

```text
Edit the attached image, but do not alter the characteristics. A man attached in the uploaded reference image ( Keep face of person 100% accurate from the reference image.  ) wearing a dark green hooded jacket. He has a moderately muscular build. The man is seated at a wooden table in front of a wooden wall. Playing cards float around him and on the table. He gazes intently at the observer with a slightly furrowed brow, his right hand raised with an open palm, as if performing a magic trick, while his left hand rests on his chin, appearing to be in meditation. Behind him, a framed photograph of two men hangs on the wall. The lighting is warm and soft, creating a dramatic atmosphere, with shadows adding depth. The composition is centered, with shallow depth of field, focusing on the man. Image clarity: 4k
```

#### Santorini Golden Hour Portrait
**Category:** photo editing  
**Difficulty:** advanced  
**Goal:** Place the subject into a cinematic Santorini scene while preserving her true appearance and lighting realism.

```json
{
  "prompt": "Ultra-realistic cinematic photo of a woman standing on a white terrace in Santorini, Greece. She faces the horizon with a calm, confident expression, hands resting on the wall. She wears a light beige linen blouse, white linen trousers, and sandals. A straw hat and sunglasses complete the Mediterranean look. The terrace overlooks white houses, blue sea, and a golden sunset sky. Lighting is warm and natural, golden hour tones. Style: cinematic, elegant, serene, 8K detail, Mediterranean vibe.",
  "instructions": "Use the user's reference image to keep her real face, hairstyle, and features. Maintain natural lighting, realistic texture, and Santorini atmosphere.",
  "settings": {
    "style": "cinematic",
    "lighting": "warm_natural",
    "mood": "serene_elegant",
    "quality": "ultra_realistic_8k"
  }
}
```

#### Nostalgic Flash Snapshot
**Category:** photo editing  
**Difficulty:** medium  
**Goal:** Recreate the candid feel of a 1990s point-and-shoot camera with authentic lighting and memorabilia.

```text
Edit Without changing your original face, create a portrait of a man attached in the uploaded reference image ( Keep face of person 100% accurate from the reference image. ) captured through a point-and-shoot camera from the 1990s using aggressive direct flash.  He wears a red ADIDAS sweatshirt from the 90s. He smiles weakly, relaxed, in front of a white wall full of old posters, Polaroids and stickers. the soft chaos of a personal space The lighting seems nostalgic and intimate, like a sincere snapshot of fan old photo album.
```

#### Dual-Scene Billboard Hero
**Category:** photo editing  
**Difficulty:** advanced  
**Goal:** Showcase the subject in a luxury advertising concept with matched billboard and real-world scenes.

```text
"Ultra-realistic daytime portrait including my real face, showing me as a tall, handsome, muscular Khmer man with smooth glowing tan skin and a clean radiant face.
Scene 1: Inside a large modern city billboard showing me wearing a luxurious long-sleeve white silk outfit with a silver Rolex on my right wrist, holding a clear pure water bottle with a label that says 'Life & Water' in elegant font. On the billboard appears the English phrase 'Water is Life' surrounded by soft glowing lightand a circular water ripple effect, giving a fresh and dynamic look.
Scene 2: I stand confidently in front of the same billboard on a busy street, wearing the same luxurious white silk long-sleeve outfit, looking handsome and elegant just like in the billboard. Bright daylight, clear sky, natural reflection light on the billboard text and bottle, cinematic realistic atmosphere, modern city background with people and vehicles."Don't change face 
Signature: Shreya Yadav
```

#### Studio Fashion Editorial
**Category:** photo editing  
**Difficulty:** advanced  
**Goal:** Deliver a high-end studio portrait with dramatic yet realistic fashion lighting in ultra-high resolution.

```yaml
generate image:
  resolution: 16K
  subject: same man as reference
  description: >
    A hyper-realistic, studio-style photoshoot of the man, posing confidently
    in front of a clean grey studio background. He is wearing a sleek black outfit
    that complements the lighting. The lighting setup is minimal but fully focused
    on him — emphasizing his face and upper body, creating cinematic shadows and
    soft contrast. The mood is confident, elegant, and fashion-forward, as if from
    a high-end magazine shoot.
  details:
    - professional studio environment
    - smooth grey background
    - black outfit
    - minimal, focused light
    - cinematic depth of field
    - ultra-sharp focus
    - realistic skin tone and shadows
    - Vogue editorial style
    - photorealistic HDR rendering
  camera:
    lens: 85mm
    aperture: f/1.8
    iso: 100
    lighting: softbox keylight with rim light
  style: high-end fashion photography
  quality: cinematic, 16K, HDR, realistic
```

#### Cyberpunk Oracle
**Category:** photo editing  
**Difficulty:** advanced  
**Goal:** Craft a cinematic cyberpunk portrait anchored by the subject's authentic facial features.

```json
{
  "prompt": "A cinematic, hyper-realistic portrait of a woman (use the user's face) seated in a grand, ornate dark armchair. She wears a dark trench coat over a crisp suit, accessorized with distinctive round sunglasses, giving her an enigmatic and composed aura. Her posture is intentional and confident, with both hands extended forward, The background is a dark, almost sterile room illuminated by cascading green digital code, flowing down the walls or appearing projected, evoking a simulated reality. Dramatic lighting casts deep shadows, highlighting her expression and the gravity of the choice she presents. The overall mood is tense, mysterious, and cinematic, inspired by cyberpunk aesthetics.",
  "instructions": "Use the user's reference image to perfectly preserve her facial features, hairstyle, and natural expressions. Maintain ultra-realistic textures, dramatic lighting, and a cinematic feel. Ensure the green digital code is visually prominent and immersive, while the character remains sharp and dominant in the frame.",
  "settings": {
    "style": "cyberpunk_cinematic",
    "lighting": "dramatic_shadowed",
    "mood": "mysterious_and_authoritative",
    "quality": "ultra_realistic_8K",
    "aspect_ratio": "3:4"
  }
}
```

### Stylized Transformations & Illustration Prompts

Creative re-interpretations that push nanoBanana into stylized or illustrative territory while respecting the subject's likeness.

#### Vector Portrait Bloom
**Category:** illustration  
**Difficulty:** advanced  
**Goal:** Produce a modern vector portrait with floral watercolor backdrop and exact facial fidelity.

```text
Create a highly detailed vector-style illustration with bold outlines and rich shading, inspired by modern digital portrait art.

Use the uploaded photo as the facial reference, ensuring the face is 99.99% identical to the reference in terms of facial structure, expression, and skin tone accuracy.

The subject is a handsome 
 man wearing a stylish red jacket layered over a crisp white shirt. The outfit should look modern, neat, and complement the character's gentle and confident charm.

Maintain clean vector lines, strong color contrast, and subtle crosshatching textures for depth in a comic or stylized hand-drawn portrait.

The background should be a soft watercolor floral theme, blending gentle pastels and artistic brush textures for a dreamy aesthetic. Ensure the portrait ratio is 3:4, framing from the shoulders up, with even, realistic lighting that enhances his facial features. Don't change face.
```

#### Plush Poster Remaster
**Category:** stylization  
**Difficulty:** medium  
**Goal:** Rebuild a movie poster entirely in plush-toy form without losing the original composition.

```text
Restyle the reference movie poster entirely in plush toy style. Keep the original composition, layout, colors, and lighting exactly the same. Transform all characters, text, and objects into handcrafted soft plush figures made of felt and fabric, with visible stitching, seams, and soft textures. Surfaces should appear fluffy, padded, and slightly rounded, as if the entire poster were made from stuffed toys. Maintain realistic depth, shading, and proportions so it looks like a plush recreation of the original poster
```

#### Winter Sticker Sheet
**Category:** illustration  
**Difficulty:** medium  
**Goal:** Turn a single portrait into nine expressive 3D stickers while preserving outfit consistency.

```text
Create an image with nine cartoon 3D stickers from a person's photo.

Place the stickers on a 1:1 (square) sheet of paper in a 3x3 grid.

three rows of three.

Each sticker is the same size, with equal spacing between them.

Maintain your appearance, facial features and resemblance to the photo.

The clothes are the same in all stickers: a blue winter jacket, a white knitted hat with a red pompom, a red scarf and mittens.

Each sticker is a separate mini-scene with a unique emotion and small elements near the character (near the head, hands, or in the air in the foreground).

1. Smiling happily, snowflakes swirling around.

2. Holds a mug of cocoa, steam rising from it.

3. Looks in surprise at the large snowflake in his palm.

4. Laughs cheerfully, adjusts his scarf.

5. Winks, a snowflake hovers nearby.

6. Folds her hands into a heart shape, with a pink, sparkling heart next to her.

7. Blows on his hands, steam comes out of his mouth.

8. Throws a snowball into the air, looking at it with delight. 9. Smiles dreamily, holding two pink hearts nearby.

Style: Cartoon 3D, soft light, bright colors (blue, white, red), clean background (light beige), white outline and light shadow on each sticker.
```

### Technique Reference Blocks

Supporting context passages for nanoBanana sessions where art history or stylistic grounding improves the final render.

#### Chiaroscuro Primer
**Category:** reference  
**Difficulty:** easy  
**Goal:** Provide the model with a concise explanation of the chiaroscuro technique to anchor stylistic prompts.

```text
Chiaroscuro is an artistic technique that involves the use of strong contrasts between light and dark to create depth, volume, and a sense of three-dimensionality in a two-dimensional work, such as a painting or drawing. The term comes from the Italian words "chiaro," meaning light or clear, and "scuro," meaning dark or obscure.
This technique has been used by many artists throughout history, but it became particularly prominent during the Renaissance and Baroque periods. Some of the most famous examples of chiaroscuro can be found in the works of artists like Caravaggio, Rembrandt, and Leonardo da Vinci. These artists used chiaroscuro to create dramatic effects, emphasize certain elements within their compositions, and convey a sense of mood and atmosphere.
```

---

## 🤝 Contributing

We welcome contributions that improve or extend **Google nanoBanana** prompts in this catalog. Before submitting a pull request, review the criteria in [CONTRIBUTING.md](CONTRIBUTING.md) to ensure your addition keeps the focus on nanoBanana and maintains facial-fidelity safeguards.

