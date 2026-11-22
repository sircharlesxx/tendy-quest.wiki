# Level Walkthroughs & Bosses

## Level 1: The 1,200 Sq Ft Apartment (Co-Op Gate)

You start at **17cm Tiny Toy** size (`0.55` scale) next to a stack of pancakes on the Breakfast Island with **5 Hearts**.

### Growth Milestones

| Tendies Eaten | Size Tier | Height / Scale | Perk |
| :---: | :--- | :--- | :--- |
| `0 – 3` | **Tiny Toy** | `17cm` (`0.55` scale) | Agile double-jumps & belly dash to climb furniture and dodge clutter (Ricos Nacho Cheese Cups, Game Controllers, Headphones). |
| `4 – 7` | **Counter Climber** | Scaling upward | Faster stride, higher jumps, wider reach. |
| `8 – 11` | **Kid Size** | Past `2.2` scale | Immune to Kale Slime slowdowns; bowl Broccoli & Carrots across the room on contact (`+250 pts`). |
| `12 / 12` | **ADULT - OPEN FRIDGE!** | `180cm` (`6.0` scale) | Ready to open the **Giant Refrigerator** on the North Kitchen wall. |

**Co-Op Requirement:** The top-right HUD displays `ONLINE: X/4 | LVL1 READY Y/Z`. Every active Level 1 player in the shard must individually collect `12/12` Golden Tendies before the Giant Refrigerator can be opened to trigger **Mom's Boss Fight**.

---

## Boss 1: Stan's Mom (Lightsaber Duel)

- **Scaled Integer HP:** Mom's health bar scales with active players in the shard: `200 + (players - 1) * 120` (`200` for 1 player, `320` for 2, `440` for 3, `560` for 4).
- **Combat Tips:**
  - Tap `Click` / `J` / `X` (or `RB`/`RT`) for light slashes, or hold to charge a heavy slash.
  - Hold `Right-Click` / `R` / `LT` to block; raise your block right before impact for a **Perfect Block (Parry)**.
  - Use `Shift` / **ROLL** to dodge, `Tab` / `R3` to lock on, and `Q` / `Y` for Estus healing.
  - Saber damage is synced across all squadmates in the shard.

---

## Level 2: Cedar Rapids & Crew Recruitment

After defeating Mom, pick your hero on the **Character Select** screen and step into **Cedar Rapids** (`20 Hearts`).

1. **Find All 4 Crew Members + Scooter Vendor Smoke Break:**
   - The 50 growth-fueling City Tendies stay dimmed and locked until you locate all four crew members (each spawns at a random sidewalk spot per run; within ~35 m they call out and appear on your radar) and visit the **Scooter Vendor** inside **Pub 217** (amber radar marker).
   - Each crew member triggers an animated cutscene before joining your squad. *(Hold `Enter`, `Start`, or **SKIP** anytime to skip a cutscene.)*
2. **Driver's License & Vehicles:**
   - Find the spinning blue-beacon **Driver's License** card on a kerbside to hijack traffic cars or drive the parked car (`F` / `E`).
   - Unlock your **Veo Electric Scooter** via the phone (`P` / `LB`).
3. **Grow to 6500cm Kaiju:**
   - Collect **50/50 City Tendies** to tower over Cedar Rapids at **6500cm** and confront **Giant Lexie**!

---

## Late-Game Finale (Spoilers)

<details>
<summary>Click to expand: Turn-Based 5-Hero RPG Lexie Showdown & Ending</summary>

### Boss 2: Giant Lexie (Turn-Based 5-Hero RPG Battle)

Reaching `50/50` City Tendies and engaging **Giant Lexie** transitions into `GameState::LexieBattle` (testable anytime with `?lexie_battle=1`), set to a **156 BPM symphonic JRPG final-boss theme**:

- All 5 heroes (**Stan**, **Glenn**, **Nate**, **Derek**, **TJ**) stand in classic RPG formation with rhythmic idle sway and damage recoil animations.
- Each hero has a **Light** and **Heavy** signature move (including stuns like Nate's *Lazy Eye Stun* and TJ's *Broken Ankle Complain Stun*, Stan's *The Cycle* spin-dash + 4-hour nap, Derek's *Kamehameha*, Glenn's *Powerbomb*, and TJ's *Spirit Bomb* rallying Cedar Rapids' golden tendies).

### Victory & Dusk Meltdown Ending

Defeating Lexie awards **`+100 TW`**, triggers a John Carpenter's *The Thing*-style practical-effects meltdown against a **Cedar Rapids dusk cityscape** (illuminated downtown skyline, Cedar River bridge, and a distant burning Quaker Oats mill), and permanently unlocks **Post-Game Free Mode**.

</details>
