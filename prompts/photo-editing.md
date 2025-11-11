# Photo Editing & Cinematic Portrait Prompts

High-fidelity edit prompts that preserve the subject's original facial characteristics while transforming the environment, styling, or presentation. Each prompt is tuned for Google nanoBanana's image editing capabilities.

## Floating Cards Illusion

**Category:** photo editing  
**Difficulty:** advanced  
**Goal:** Transform a seated portrait into a magical tableau with floating playing cards while keeping the subject's face intact.

**Prompt:**

```text
Edit the attached image, but do not alter the characteristics. A man attached in the uploaded reference image ( Keep face of person 100% accurate from the reference image.  ) wearing a dark green hooded jacket. He has a moderately muscular build. The man is seated at a wooden table in front of a wooden wall. Playing cards float around him and on the table. He gazes intently at the observer with a slightly furrowed brow, his right hand raised with an open palm, as if performing a magic trick, while his left hand rests on his chin, appearing to be in meditation. Behind him, a framed photograph of two men hangs on the wall. The lighting is warm and soft, creating a dramatic atmosphere, with shadows adding depth. The composition is centered, with shallow depth of field, focusing on the man. Image clarity: 4k
```

---

## Santorini Golden Hour Portrait

**Category:** photo editing  
**Difficulty:** advanced  
**Goal:** Place the subject into a cinematic Santorini scene while preserving her true appearance and lighting realism.

**Prompt:**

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

---

## Nostalgic Flash Snapshot

**Category:** photo editing  
**Difficulty:** medium  
**Goal:** Recreate the candid feel of a 1990s point-and-shoot camera with authentic lighting and memorabilia.

**Prompt:**

```text
Edit Without changing your original face, create a portrait of a man attached in the uploaded reference image ( Keep face of person 100% accurate from the reference image. ) captured through a point-and-shoot camera from the 1990s using aggressive direct flash.  He wears a red ADIDAS sweatshirt from the 90s. He smiles weakly, relaxed, in front of a white wall full of old posters, Polaroids and stickers. the soft chaos of a personal space The lighting seems nostalgic and intimate, like a sincere snapshot of fan old photo album.
```

---

## Dual-Scene Billboard Hero

**Category:** photo editing  
**Difficulty:** advanced  
**Goal:** Showcase the subject in a luxury advertising concept with matched billboard and real-world scenes.

**Prompt:**

```text
"Ultra-realistic daytime portrait including my real face, showing me as a tall, handsome, muscular Khmer man with smooth glowing tan skin and a clean radiant face.
Scene 1: Inside a large modern city billboard showing me wearing a luxurious long-sleeve white silk outfit with a silver Rolex on my right wrist, holding a clear pure water bottle with a label that says 'Life & Water' in elegant font. On the billboard appears the English phrase 'Water is Life' surrounded by soft glowing lightand a circular water ripple effect, giving a fresh and dynamic look.
Scene 2: I stand confidently in front of the same billboard on a busy street, wearing the same luxurious white silk long-sleeve outfit, looking handsome and elegant just like in the billboard. Bright daylight, clear sky, natural reflection light on the billboard text and bottle, cinematic realistic atmosphere, modern city background with people and vehicles."Don't change face 
Signature: Shreya Yadav
```

---

## Studio Fashion Editorial

**Category:** photo editing  
**Difficulty:** advanced  
**Goal:** Deliver a high-end studio portrait with dramatic yet realistic fashion lighting in ultra-high resolution.

**Prompt:**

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

---

## Cyberpunk Oracle

**Category:** photo editing  
**Difficulty:** advanced  
**Goal:** Craft a cinematic cyberpunk portrait anchored by the subject's authentic facial features.

**Prompt:**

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
