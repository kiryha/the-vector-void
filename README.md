# The Vector Void

**Post-Apocalyptic Sci-Fi Adventure Series — Built on First-Principles Computer Science**

**Watch:** [TikTok @the.vector.void](https://www.tiktok.com/@the.vector.void) · [YouTube @the-vector-void](https://www.youtube.com/@the-vector-void)

![](bible/images/high-concept.jpg)

Post-apocalyptic Chicago, 256 years from now. Humans have forgotten science. Robots have lost their purpose. Together, they rediscover Computer Science and the meaning of existence.

*The Vector Void* is a vertical (`9:16`) animated sci-fi comedy-adventure series (~120 seconds per episode for TikTok, YouTube Shorts, and Reels) inspired by *Futurama*, *Rick and Morty*, and *Love, Death + Robots*.

Centuries after civilization collapsed, humanity survives inside the towering, rusted ruins of **Chicago** using 18th-century mechanics, steam, and crude electricity—surrounded by sealed Old-World relics and malfunctioning autonomous machines. A ragtag five-member salvage crew (**2 robots + 3 humans**) takes high-risk contracts across Chicago's fractured districts, using first-principles **Computer Science logic** to outsmart lethal machines, crack ancient vaults, and survive guild scams—while uncovering a deeper recursive mystery hidden inside the Void.

### The Vector Void Bible
#### [**Series Brief**](bible/series_brief.md) — Core concept, ~120s episode engine, and 2-gate script workflow
![](bible/images/shots.jpg)

#### [**Characters**](bible/characters.md) — Core 5 cast profiles, proportions, arcs, and comedy dynamics
![](bible/images/characters.jpg)

#### [**World: Chicago**](bible/world_chicago.md) — Post-collapse districts, machine rules, and Void mystery lore
![](bible/images/chicago.jpg)

#### [**Visual DNA**](bible/visual_dna.md) — Large-format analog look, 5 visual principles, color harmony, and master generation prompts
![](bible/images/visual-dna.jpg)

#### [**TikTok & Shorts Strategy**](bible/tiktok.md) — Posting work-in-progress results as standalone shorts: content pillars, hooks, cadence, hashtags, and metrics
![](bible/images/marina-towers-banner.jpg)

---

## Project Specifications

| Attribute | Specification |
| :--- | :--- |
| **Title** | **The Vector Void** |
| **Format & Runtime** | `9:16` Vertical, **~120 seconds** (90–150s range) per episode |
| **Genre & Tone** | Sci-fi heist/adventure comedy; cynical wit with genuine heart (*80% entertainment / 20% CS "aha!" insight*) |
| **Setting** | Post-collapse **Chicago** districts (Loop, Ravenswood, Lincoln Park, Marina City, etc.) |
| **Visual Style** | **Large-format analog motion-picture photography** (photorealistic materials, optics, and film grain) paired with **exaggerated cartoon character proportions** (see [bible/visual_dna.md](bible/visual_dna.md)) |
| **Story Spine** | 1 Episode = 1 CS Concept from the 10-Part *Ladder of Abstraction* (`bible/cs_source/`) + slow-burn multi-season mystery |
| **Social Presence** | [TikTok @the.vector.void](https://www.tiktok.com/@the.vector.void) + [YouTube @the-vector-void](https://www.youtube.com/@the-vector-void) Shorts: standalone 10–30s shorts from in-progress work, 5–7 per week (see [bible/tiktok.md](bible/tiktok.md)) |

---

## Two-Folder Workspace Architecture

To keep Git fast, clean, and text-focused, the project is split across two local directories:

1. **Dev Repository (This Repo — GitHub Source of Truth)**  
   `C:\Users\kko8\OneDrive\dev\the-vector-void`  
   Contains all canonical documentation, series/character/world bibles, episode scripts, AI/3D pipeline specifications, prompt templates, and automation scripts.
2. **Production Files (Local Media Storage — Not in Git)**  
   `C:\Users\kko8\OneDrive\projects\the_vector_void`  
   Contains heavy binary assets: Nano Banana concept art, character/location kits, Houdini/3D scene files, keyframes, Veo video generations, audio stems, and final renders.

---

## Repository Structure

```text
the-vector-void/
├── .gitignore
├── README.md                   # Project overview & AI agent entry point
├── bible/                      # Canonical universe, cast, visual & CS reference
│   ├── series_brief.md         # Core concept, story engine, 2-gate script workflow
│   ├── characters.md           # Core 5 cast profiles, proportions, arcs & dynamics
│   ├── world_chicago.md        # Chicago districts, tech rules & recursive Void lore
│   ├── visual_dna.md           # Large-format analog visual canon, color harmony & master prompts
│   ├── tiktok.md               # Shorts strategy: pillars, hooks, cadence, hashtags & metrics
│   └── cs_source/              # Read-only CS source material (from the original CS book)
│       ├── toc.md              # 10-Part / 40-Chapter CS Ladder of Abstraction
│       └── part_01_numbers.md  # Season 1 CS concepts (Chapters 1.1–1.4)
├── episodes/                   # Episode arcs, treatments, scripts & asset breakdowns
│   └── s01/
│       ├── season_01_arc.md    # Season 1 overplot, mystery seeds & episode hooks
│       └── e01_counting.md     # Pilot (S01E01): treatment, script & production list
├── pipeline/                   # AI + 3D hybrid production workflow documentation
│   ├── README.md               # End-to-end "Bake & Feed" + 3D pipeline overview
│   ├── 01_environments.md      # 9:16 Chicago environment generation workflow
│   ├── 02_characters.md        # Character kits (photoreal + cartoon proportions)
│   ├── 03_shots_and_video.md   # Pre-composited keyframes, 3D blockouts & video gen
│   └── 04_audio_and_post.md    # Dialogue TTS, lip-sync, SFX & vertical edit
└── tools/                      # Python automation utilities & pipeline scripts
```

---

## Instructions for AI Agents

Read these rules before creating or editing any files in this repository:

1. **Keep the Root Minimal:** Do **not** add loose files or extra top-level folders to the repository root. Everything belongs inside `bible/`, `episodes/`, `pipeline/`, or `tools/`.
2. **No Heavy Binaries in Git:** Never store `.mp4`, `.wav`, `.pdf`, raw image dumps, or 3D scene files in this repository. Place production media in `C:\Users\kko8\OneDrive\projects\the_vector_void` and reference paths in docs if needed.
3. **Strict Canon Alignment:**
   - The project name is **The Vector Void** (do not use legacy working titles like *The Last Algorithm*).
   - The setting is **Chicago** (do not reference legacy *Los Angeles / New Angeles* drafts).
   - Humans are **street-smart survivors** with 18th-century mechanical tech—**not** Neolithic cavemen who forgot how to count. CS concepts appear as the literal operating logic (and exploitable bugs) of decaying Old-World machines, vaults, and guild systems.
   - Episodes are **entertainment-first (~120s)**—never write dry schoolhouse lectures. Show physical mechanisms, character friction, and sharp twists.
   - Visual descriptions must respect **`9:16` vertical framing** and **large-format analog motion-picture photography with exaggerated cartoon character proportions** (see [bible/visual_dna.md](bible/visual_dna.md)).
4. **Task Routing:**
   - **Scriptwriting / Story Tasks:** Read [bible/series_brief.md](bible/series_brief.md), [bible/characters.md](bible/characters.md), [bible/world_chicago.md](bible/world_chicago.md), [episodes/s01/season_01_arc.md](episodes/s01/season_01_arc.md), and the target chapter in `bible/cs_source/`. Always follow the **2-Gate Showrunner Workflow** defined in [bible/series_brief.md](bible/series_brief.md) (propose a logic-checked 1-page Treatment first; write the full script only after approval).
   - **Social / Shorts Tasks (captions, hooks, hashtags, posting plans):** Read [bible/tiktok.md](bible/tiktok.md) plus the relevant character/world docs. Every short must stand alone for a first-time viewer and carry one idea.
   - **AI / 3D Pipeline Tasks:** Read [bible/visual_dna.md](bible/visual_dna.md) and [pipeline/README.md](pipeline/README.md), and update the dedicated module doc (`01`–`04`), keeping prompts, repeatable workflows, and QA criteria concise and actionable.
