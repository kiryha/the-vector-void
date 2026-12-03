# S01E01 — *"The Sixth Token"*

- **Status:** `GATE 1 — TREATMENT FOR REVIEW` (Awaiting Showrunner approval before full script)
- **CS Source:** Chapter 1.1 — *One-to-One Correspondence, Data Representation & State* (`bible/cs_source/part_01_numbers.md`)
- **Target Runtime:** ~120 seconds (`9:16` Vertical)
- **Locations (Production-Minimal):**
  1. **INT. FLOODED SUB-VAULT LIFT CAGE** (Vertical iron-and-concrete shaft under Lower Wacker / Chicago River — dark teal shadows, rising water, red klaxon glow)
  2. **EXT. DUSABLE BRIDGE HEADHOUSE** (Golden-hour sunset haze, wet cobblestones — matches existing Chicago landmark plate)

---

## 1. Pitch Summary

- **Logline:** Trapped on a flooding Old-World vault elevator in Lower Wacker, the crew returns all five of their iron safety spheres—only for the blind mechanical State Tube to stop at `5 of 6`, refusing to launch until a "sixth teammate" boards.
- **CS "Aha!" (No Lecture):** A machine doesn't see *people* (Reality); it only tracks *tokens* in memory (State). Inside a blind state machine, a human life and a 35mm metal eyeball are completely identical data.
- **Ending Twist:** At street level, Maya discovers the morning entry tape really did stamp six arrivals—five for the crew, and a sixth phantom entry (`VECTOR_ID: 0000-VOID`) two seconds behind them.

---

## 2. Beat-by-Beat Visual Treatment (~120s)

### Beat 1: Cold Open — Five In, Six Counted (0:00–0:22)
- **`9:16` Opening Shot:** Looking straight down a towering, rusted concrete elevator shaft. Freezing black Chicago River water bursts through a ruptured sub-vault bulkhead below!
- **Action:** **Roberto, Max, Frank, Luna, and Maya** splash onto the grated **Old-World Freight Cage** hauling a salvaged copper-bound relic crate. Luna slams the heavy `ASCEND` lever.
- **The Hitch:** Dead *CLUNK*. A red mechanical semaphore drops: **`CREW INCOMPLETE — RETURN ALL TALLY SPHERES.`**
- **Visual Setup (3 seconds):** Beside the lever sits a thick vertical quartz **State Tube**. Roberto calmly drops a heavy 35mm iron sphere into the funnel (`CLACK — 1`). Max (`2`), Luna (`3`), Maya (`4`).
- **Joke Beat:** Everyone glares at **Frank**. Offended (*"Hey, I'm a professional!"*), Frank pulls his iron sphere from his coat and drops it in (`CLACK — 5`).
- **The Reveal:** Camera pushes tight onto the glass tube. Five iron spheres sit stacked... **stopping one empty slot below the brass `ALL-CLEAR` contact at the top.** An automated horn blares: **`5 OF 6 RETURNED. 1 WORKER STILL BELOW.`**
- **Maya (deadpan, water hitting her shins):** *"...There's five of us. Who pulled a sixth ball?"*

### Beat 2: Arguing With Hardware (0:22–0:55)
- **Action:** Freezing water rises fast toward their knees. **Luna** whips her rifle toward the dark flooded vault corridor—nobody there, just swirling debris.
- **Shortcuts Fail (Fast Physical Comedy):**
  - **Frank** swings a pry-bar at the 2-inch armored quartz State Tube—bounces right off, vibrating his teeth (`CLANG!`).
  - **Max** shoves loose hex-nuts and bolts into the funnel—an S-bend sizing gauge dumps anything smaller or sharper than a 35mm sphere straight out a side reject chute (`tink-tink-splash!`).
- **CS Friction Beat:** Frank yells at the speaker grille (*"Use your eyes, tin can, count heads!"*). **Roberto**, standing waist-deep like a polite butler, replies: *"The lift has no eyes, Frank. Reality says five humans are drowning. The tube's **State** says one human is still shopping downstairs. Until a sixth 35-millimeter sphere occupies that slot, our survival is a rounding error."*

### Beat 3: The Hack — Becoming Data (0:55–1:35)
- **The Spark:** Water surges to Maya's chest; Roberto lifts her onto the relic crate with one forklift hand. **Maya** stares at the circular `35mm` gauge ring on the funnel... then slowly turns her head to stare at **Max's 35mm round chrome left eyeball**.
- **Comedy Climax:**
  - **Max** slaps both tool-hands over his face: *"No! Nope! That is an organ, Maya, not a pebble!"*
  - **Luna** grabs Max's shoulders in an iron grip: *"Think of yourself as high-precision data."*
  - **Roberto** reaches in with surgical politeness (*POP!*—unplugging Max's glowing left optical sphere): *"Inside a state machine, Max, everything is equal. Please hold still."*
  - One-eyed **Max** flails: *"You're all dead to me! Emotionally and mathematically!"*
- **Payoff:** Maya slams Max's glowing red eyeball into the funnel. It rolls past the gauge (`CLICK`), lands atop the 5 iron spheres, and **blinks furiously inside the glass tube** as its chrome housing bridges the top brass contacts!
- **`STATE: 6/6 — CLEAR.`** Massive counterweights drop down the vertical `9:16` frame; the lift cage rockets skyward just as black river water swallows the sub-vault below!

### Beat 4: Street Level & The Void Sting (1:35–2:00)
- **EXT. DUSABLE BRIDGE HEADHOUSE — SUNSET:** Golden-amber Chicago haze, wet cobblestones, Wrigley/Loop towers looming behind. The cage crashes into the street-level lock and gates rattle open.
- **Action:** One-eyed **Max** yanks the `RESET` lever, catches his wet eyeball out of the return tray, pops it back into his socket *upside-down*, slaps his own skull until his vision rights itself: *"Stupid rusty counter! Pulled an extra ball on a bump!"*
- **The Twist (Option C Mystery Seed):** **Maya** tears off the yellowed paper **Entry Tape** stamped when they first unlocked the shaft that morning. Five crisp circular punches in a row... a tiny gap... and a **sixth punch** stamped beside a faint alphanumeric code: **`UNIT_06 // VECTOR: 0000-VOID`**.
- **Maya:** *"Frank... machines don't punch paper by accident. Did something come down with us?"*
- **Final Beat:** Close on **Frank Razor**. For half a beat, his swagger evaporates—he stares down the dark shaft like he's seen `0000-VOID` before. Then his trademark crooked grin snaps back on:
  - **Frank:** *"Relax, kid. Old iron sees ghosts all the time. Come on—hot soup's on Roberto."*
  - **Roberto (walking off into the golden street canyon):** *"I do not consume soup, Frank. Nor am I legally permitted to own money."*
- **HARD CUT TO TITLE CARD: THE VECTOR VOID.**

---

## 3. Logic & Continuity Audit (Pre-Script Check)

- **Why didn't they notice 6 spheres missing on the way down?** At the start of a contract, crews pull their own sphere from a spring-loaded dispenser one by one as they step onto the cage; nobody sees the internal counter until ascent requires `State == 0` (all pulled spheres returned). Something—or a phantom hardware trigger—pulled a 6th sphere right after the 5th person entered.
- **Why couldn't they smash the glass or drop rocks/bolts in?** Old-World industrial lockout tubes use thick armored sight-glass and a calibrated 35mm sphere gauge (like coin/ball-bearing sorters) specifically so workers couldn't cheat safety locks with gravel or bolts.
- **Why couldn't Max's eyeball short out?** It's a sealed metal-housing optical module—physically matches the 35mm sphere diameter and metallic conductivity needed to bridge the top switch, and pops right back out when the lift resets at street level.
- **Production Economy Check:** Requires only **1 claustrophobic vertical interior set** (Lift Cage + Shaft) + **1 exterior exit shot** (DuSable Bridge headhouse), zero crowd extras, and 1 hero prop (the brass-and-glass State Tube).
