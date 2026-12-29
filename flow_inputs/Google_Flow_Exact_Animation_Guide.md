# Final Cute Scene Images & Google Flow (`Veo 3.1`) Animation Prompts

Every scene start image in **`c:\Users\USER\Downloads\Video_invitation\flow_inputs\`** has now been generated & converted into a **unified, cute, simplified Pixar-3D storybook style** while preserving the verified faces of **Nilanjana**, **Bodhisatwa**, **Swapan & Shilpi Debnath**, and **Bhabatosh & Shikha Chowdhury**.

*(We also already animated Clip 1 for you at `flow_clips/01.mp4` via Hugging Face Wan 2.2 — you can inspect it or generate/replace with Veo 3.1 if you want!)*

---

## Folder Map
- **Start Frames to Upload (`flow_inputs/`):** `01_doorway_peek.jpg` through `08_groom_parents.jpg` *(+ optional `09_hands_scroll_optional.jpg`)*
- **Reference Windows & Clean Backgrounds (`flow_inputs/scene_refs/`):** Empty/trimmed reference windows & backgrounds from `wedding_video_invitation3.mp4` (`scene_01_emerald_window_bg.jpg` .. `scene_08_groom_parents_mandap_bg.jpg`) if you ever want an extra backdrop pass inside Flow
- **Verified Family Photos (`flow_inputs/family_faces/`):** Cleanly labeled individual/parent portraits
- **Save Your Flow Videos To (`flow_clips/`):** `01.mp4`, `02.mp4`, ... `08.mp4`

---

## Google Flow Settings (For Each Scene)
- **Tool Mode:** `Frames to Video` *(upload the single image listed as `Start Frame`)*
- **Model:** `Veo 3.1 - Lite` (`9:16` Portrait, `1 output`)
- *(No need to toggle audio off — I automatically mute clip audio and mix `assets/background_song.mp3` cleanly over the final 87-second edit.)*

---

## Scene-by-Scene Prompts for Google Flow

### Scene 1 — Emerald Doorway Peek (`01.mp4` — *already rendered at `flow_clips/01.mp4`, regenerate only if needed*)
- **Start Frame:** `flow_inputs/01_doorway_peek.jpg` *(extra doorway ref: `scene_refs/scene_01_emerald_window_bg.jpg`)*
- **Flow Prompt:**
```text
Smooth cute 3D animated-movie shot. The emerald-green louvered wooden door slowly swings open wider as the cute smiling Bengali bride peeks forward, blinks warmly, breaks into a happy shy smile, and tilts her head softly toward the camera while golden evening sunlight shimmers behind the doorway. Preserve exact cute face, crown, red-white saree, and emerald door. No text.
```

### Scene 2 — Rose-Pink Arch & Brass *Pradip* Diyas (`02.mp4`)
- **Start Frame:** `flow_inputs/02_pradip_arch.jpg` *(extra backdrop ref: `scene_refs/scene_02_pink_borondala_bg.jpg`)*
- **Flow Prompt:**
```text
Gentle serene 3D animation. The cute Bengali bride blinks softly, takes a calm happy breath, and slightly lowers her gaze toward the flickering brass pradip diya oil lamp flames below while her sheer rose-pink veil and subtle golden dust motes shimmer in the soft pastel rose-gold arch glow. Preserve exact face, mukut crown, saree, and lamps. No text.
```

### Scene 3 — Sunlit Veranda Walk (`03.mp4`)
- **Start Frame:** `flow_inputs/03_veranda_walk.jpg` *(extra veranda ref: `scene_refs/scene_03_veranda_steps_bg.jpg`)*
- **Flow Prompt:**
```text
Joyful storybook 3D animated walk. The smiling Bengali bride steps gracefully forward toward the camera down the sunlit cream-sandstone colonnaded veranda, her red-and-white laal-paar silk saree and sheer veil swaying softly with natural footsteps while crimson rose petals drift slowly through sunlit pillar shadows. Slow gentle camera pull-back matching her stride. No text.
```

### Scene 4 — Haldi *Sil-Nora* Grinding (`04.mp4`)
- **Start Frame:** `flow_inputs/04_haldi_silnora.jpg` *(extra ref: `scene_refs/scene_04_silnora_bg.jpg`)*
- **Flow Prompt:**
```text
Close-up cozy overhead animation. The bride's alta-painted hands wearing Sankha-Pola bangles smoothly rock the rounded stone pestle back and forth across the flat grey sil-nora slab, freshly stirring golden yellow turmeric paste as warm morning sunlight and gentle leaf shadows shimmer over the brass bowls and marigolds. Preserve exact bowls and stone. No text.
```

### Scene 5 — Gaye Holud Marigold Lotus Throne (`05.mp4`)
- **Start Frame:** `flow_inputs/05_haldi_throne.jpg` *(extra backdrop ref: `scene_refs/scene_05_haldi_lotus_bg.jpg`)*
- **Flow Prompt:**
```text
Bright cheerful golden-hour 3D animation. Seated on the pink lotus flower cushion, the joyful bride in yellow saree and floral jewelry beams happily, shifts her hands playfully in celebration, and looks toward the camera while bright marigold petals rain gently around her and hanging marigold garlands sway softly in the sunlit breeze. Preserve exact smile and yellow saree. No text.
```

### Scene 6 — Bride with Loving Parents (`06.mp4`)
- **Start Frame:** `flow_inputs/06_bride_parents.jpg`
- **Flow Prompt:**
```text
Heartwarming 3D animated family moment. Standing beside their smiling daughter in front of the sunlit Bengali doorway, the proud father in cream kurta and affectionate mother in maroon saree gently squeeze her shoulders, exchange tender proud smiles with her, and look warmly toward the camera while marigold torans sway gently overhead. Preserve all three faces, glasses, and outfits. No text.
```

### Scene 7 — Sacred *Havan* Wedding Mandap (`07.mp4`)
- **Start Frame:** `flow_inputs/07_mandap_couple.jpg` *(extra mandap ref: `scene_refs/scene_07_sampradan_mandap_bg.jpg`)*
- **Flow Prompt:**
```text
Romantic glowing evening 3D wedding animation. Behind the brightly flickering sacred havan fire with rising golden embers at the bottom, the Bengali groom in white topor and crimson gold-embroidered kurta gently squeezes the smiling bride's hand as they exchange tender shy glances and smile happily toward the camera while dreamy bokeh fairy lights twinkle and rose petals drift softly down. No text.
```

### Scene 8 — Groom with Loving Parents (`08.mp4`)
- **Start Frame:** `flow_inputs/08_groom_parents.jpg` *(extra veranda ref: `scene_refs/scene_08_groom_parents_mandap_bg.jpg`)*
- **Flow Prompt:**
```text
Joyful 3D animated family blessing shot. In the warm fairy-lit courtyard veranda, the proud father in cream panjabi and smiling mother in teal-gold saree lovingly pat and embrace the beaming groom in his tall white topor and red embroidered kurta, sharing warm affectionate nods and festive smiles as courtyard lanterns glow softly. Preserve all three faces and glasses. No text.
```

### *(Optional)* Scene 9 — Overhead *Alta* Couple Hands (`09.mp4`)
- **Start Frame:** `flow_inputs/09_hands_scroll_optional.jpg`
- **Flow Prompt:**
```text
Gentle top-down animation over antique cream parchment. The bride's alta-painted hands at the top edge slightly sway the white jasmine garland strings while the groom's cuff at the bottom softly holds the fresh green betel leaf. Keep the central parchment completely empty, bright, motionless, and free of any text.
```

---

## Final Assembly
Save your downloaded clips into **`c:\Users\USER\Downloads\Video_invitation\flow_clips\`** (`02.mp4` .. `08.mp4` — `01.mp4` is already there!), then say **"clips are ready"** and I will splice them smoothly with the opening emerald shutter doors, rotating *Sankha-Pola* bangles, *Kalash* & banana leaves, stepping *alta payer chap*, Bengali/English Wedding & Reception cards, `ধন্যবাদ` finale, and your `assets/background_song.mp3`!
