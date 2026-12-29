# Series Creation Brief — *The Vector Void*
![](images/shots.jpg)

## 1. High Concept

Centuries after global collapse, humanity survives in the vertical steel-and-stone ruins of **Chicago**. Society runs on **18th-century mechanics, steam, metallurgy, and crude wiring**, grafted directly onto hollow skyscrapers, rusted 'L' tracks, and jammed bascule bridges. People are street-smart traders, guild artisans, and scavengers—not cavemen—but precision manufacturing, microchips, and theoretical Computer Science are lost arts.

Beneath and inside the ruins, **Old-World autonomous machines still run**: quarantine airlocks, automated vault ledgers, railway switches, defense turrets, and climate cores. Decaying, literal-minded, and glitching at the hardware level, these relics kill anyone who tries to brute-force them.

Our heroes—a five-person salvage and troubleshooting crew (**2 specialized robots + 3 humans**) operating out of the Robot Union Stock Yards and Ravenswood—take dangerous contracts across Chicago's districts. To survive heists, disarm malfunctioning relics, and expose guild scams, they must **think like a machine**: exploiting and reconstructing first-principles Computer Science concepts one adventure at a time.

### The Deep Layer (Multi-Season Mystery)
Across standalone episodes, subtle anomalies accumulate—impossible architectural seams Frank spots, corrupted coordinates (`Vectors`), and machines resetting in ways physics shouldn't allow—pointing toward a larger, mind-bending twist behind the collapse and the true nature of **The Vector Void**.

---

## 2. Tone & Entertainment Ratio

- **References:** *Futurama* (ensemble chemistry & workplace absurdity), *Rick and Morty* (high-concept sci-fi mechanics pushed to dark comedic extremes), *Love, Death + Robots* (tactile large-format analog visual punch & twist endings).
- **Entertainment First (~80% Adventure & Comedy / ~20% CS "Aha!"):**
  - **Never lecture.** Characters never pause danger to teach a school lesson or point at floating classroom diagrams.
  - **CS is the heist/survival mechanic:** Every CS chapter from `bible/cs_source/` becomes a physical trap, a broken machine rule, or a clever exploit ("the cliff"). The audience understands *state*, *overflow*, *binary*, or *hash collisions* effortlessly because watching the crew survive it makes the logic visceral and funny.
- **Humor Style:** Friction-driven banter, cynical wit with genuine loyalty underneath, and machines taking human shortcuts catastrophically literally.

---

## 3. Format & Pacing (~120 Seconds, `9:16` Vertical)

Designed for fast, high-retention sci-fi storytelling without filler, while keeping 3D/AI shot counts achievable for solo production.

- **Aspect Ratio:** `9:16` vertical (composed natively along the Y-axis—deep street canyons, towering robots, vertical vaults, bridges, and shafts).
- **Target Runtime:** **~120 seconds** (acceptable window: **90–150 seconds**, roughly 18–28 shots).
- **120-Second Structural Rhythm:**
  1. **0:00–0:15 | Cold Open Hook:** Immediate visual tension, mid-heist danger, or sharp character gag. Drop straight into the problem—zero throat-clearing exposition.
  2. **0:15–0:45 | The Glitch / Trap:** A contract goes sideways. An Old-World machine, lock, or guild system behaves according to a strict, unforgiving CS rule; normal human force or Frank's street shortcut makes it worse.
  3. **0:45–1:25 | The Hack (CS in Action):** Maya spots the pattern, Roberto identifies the structural rule, Max rigs a scrappy physical contraption, and Luna forces execution under fire.
  4. **1:25–1:50 | The Cliff / Twist:** The hack works—*too* literally—exposing the edge case ("every abstraction has a cost") or flipping the stakes on the client/antagonist.
  5. **1:50–2:00 | Punchline + Sting:** A dry comedic button (plus an occasional 2-second background breadcrumb for the overarching Void mystery).

---

## 4. Core World & Story Rules

1. **No Caveman Amnesia:** Humans in Chicago know everyday numbers, weights, money, and gears. What they lack is **formal computation and systems architecture**—why a machine wraps `255 + 1` back to `0`, why an un-indexed vault takes forever to search, or why a blind sensor treats a decoy rock identically to a person.
2. **Robot Knowledge Constraint (Why Robots Aren't Wikipedia):**
   - **Domain Locking:** Surviving robots have narrow industrial firmware (Roberto = warehouse logistics/order; Max = mechanical/electrical repair). Neither possesses the complete theoretical ladder.
   - **Memory Decay:** Centuries without fabs have left corrupted sectors, missing indexes, and rigid legacy taboos. Robots remember *procedures*, while humans supply leaps of intuition and meaning.
3. **Production-Conscious Writing:** Every episode should maximize impact using **1–2 primary locations**, clear physical props (levers, tokens, relays, gauges, punch-plates), and tight visual gags rather than crowd scenes of hundreds of extras.

---

## 5. Visual Direction Summary

- **Photorealistic World & Materials + Exaggerated Cartoon Proportions:**
  - **Surfaces, Lighting & Optics:** Large-format analog motion-picture photography—oxidized steel, wet cobblestones, warm tungsten practicals, sunset haze, shallow depth of field, subtle optical halation, and fine organic film grain (full look-dev & prompts in [bible/visual_dna.md](visual_dna.md)).
  - **Character Design:** Expressive, **exaggerated cartoon silhouettes and facial/body proportions** (distinctive head-to-body ratios, stylized silhouettes, readable micro-silhouettes in vertical `9:16`), rendered with 100% physically plausible skin pores, fabric weaves, grease, rust, and weathered paint.

---

## 6. 2-Gate "Showrunner" Script Workflow

To move rapidly from CS concept to production without getting bogged down in multi-stage paperwork while maintaining 100% plot logic:

### Gate 1 — Pitch & Logic-Checked Treatment (~1 Page)
Before writing dialogue, produce a tight 1-page treatment containing:
1. **Logline, CS Mechanic & Twist** (3–4 sentences).
2. **Beat-by-Beat Visual Story** (~120s flow, written for `9:16` framing and minimal location/asset overhead).
3. **Logic & Continuity Audit** (explicit check confirming zero causal plot holes, consistent tech limits, and natural character motivations).

*Stop after Gate 1 for Showrunner review, discussion, and adjustments.*

### Gate 2 — Production Script + Asset Breakdown
Once Gate 1 is approved:
1. **Full ~120s Script:** Crisp action lines, punchy character dialogue, visual gags, and sound cues—already paced and comedy-polished.
2. **Production Breakdown:** Concise list of required Locations, Characters, Hero Props, and Key Visual Shots ready for the `pipeline/` workflow.
