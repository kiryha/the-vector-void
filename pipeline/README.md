# AI + 3D Production Pipeline — Overview

> **Status:** Initialized placeholder structure. Detailed R&D, prompt templates, and tool configurations will be documented here in dedicated AI workflow sessions.  
> **Production Media Root:** `C:\Users\kko8\OneDrive\projects\the_vector_void`

---

## Core Strategy: "Bake & Feed" + 3D Hybrid

Treat image models and 3D blockouts as the **world/compositor ("Bake")**, and video generation models strictly as the **motion engine ("Feed")**—never rely on video generation alone to invent consistent characters, props, and staging from scratch.

### Pipeline Stages

1. **[01_environments.md](./01_environments.md) — Environment Kits (`9:16`)**  
   Character-free post-collapse Chicago master plates, reverse angles, and optional 3D/Houdini layout passes.
2. **[02_characters.md](./02_characters.md) — Character & Prop Kits**  
   Consistent multi-angle character sheets combining **exaggerated cartoon proportions** with **large-format analog photorealistic materials/lighting**.
3. **[03_shots_and_video.md](./03_shots_and_video.md) — Keyframe Baking & Motion**  
   Pre-compositing characters + props + environments into locked "Shot 0" master keyframes, then driving motion via Veo / 3D camera guides.
4. **[04_audio_and_post.md](./04_audio_and_post.md) — Voice, Lip-Sync, SFX & Edit**  
   Decoupled character TTS voices, external lip-sync pass, sound design, and final `9:16` ~120s assembly.

---

## Global Technical Targets
- **Framing:** `9:16` vertical (native Y-axis composition, never cropped from `16:9`).
- **Look:** Large-format analog motion-picture photography—fast cinema optics, shallow depth of field, subtle halation, organic film grain, and photorealistic textures over stylized cartoon character silhouettes (canonical look-dev & master prompts in [bible/visual_dna.md](../bible/visual_dna.md)).
- **Asset Storage:** Store all generated kits, plates, renders, and clips under `C:\Users\kko8\OneDrive\projects\the_vector_void`.
