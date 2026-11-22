# Controls & Modes

Tendy Quest supports **Desktop (Mouse + Keyboard)**, **PC Gamepad (W3C Gamepad API)**, and **Mobile / Tablet Touch** with a responsive `100dvh` viewport.

---

## Desktop (Mouse + Keyboard)

| Action | Input |
| :--- | :--- |
| **Move / Steer** | `W A S D` or Arrow Keys |
| **3D Camera Look** | Move Mouse (`Click` locks cursor) |
| **Camera Zoom** | Mouse Scroll Wheel |
| **Jump / Double-Jump** | `Space` |
| **Belly Dash / Boost** | `Shift` (Left or Right) |
| **Lightsaber (Saber Fights)** | Tap `Click` / `J` / `X` to slash; hold to charge heavy; `Shift` to dodge roll |
| **Saber Block / Parry** | Hold `Right-Click` or `R` (raise right before impact for a Perfect Block) |
| **Strafe / Lock-On** | Hold `V` to strafe (auto while blocking/locked on); `Tab` to Lock-On |
| **Mount / Dismount Scooter or Car** | `F` |
| **Ride Ferris Wheel / Hop Off** | `F` on boarding platform (scroll wheel switches gondola vs outside view) |
| **Skate Park / Scooter Stunts** | `Space` to jump; hold `W` down a wall to pump; `Space` onto rail/ledge to grind (`A`/`D` balance); in air hold `Space` to backflip, tap `Space` for tailwhip, `A`/`D` to spin |
| **Phone / Veo Unlock** | `P` |
| **Estus Heal** | `Q` |
| **Pause Menu** | `Esc` or `H` |
| **Mute / Unmute Audio** | `M` |
| **Skip Cutscene** | Hold `Enter` |

---

## PC Controller (Gamepad)

| Action | Input |
| :--- | :--- |
| **Move / Steer** | Left Stick or D-Pad |
| **3D Camera Look** | Right Stick |
| **Jump / Double-Jump / Confirm** | `A` (`Cross`) |
| **Belly Dash / Boost** | `B` (`Circle`) |
| **Mount Scooter / Car / Ferris Wheel** | `X` (`Square`) |
| **Estus Heal** | `Y` (`Triangle`) |
| **Phone / Veo Unlock** | `LB` (`L1`) |
| **Attack / Heavy Charge** | `RB` (`R1`) or `RT` (`R2`) |
| **Saber Block (Hold)** | `LT` (`L2`) |
| **Strafe / Lock-On** | `L3` (strafe) / `R3` (lock-on) |
| **Pause Menu / Skip Cutscene** | `Start` / `Options` (hold to skip cutscenes) |

---

## Mobile / Tablet Touch

- **Move:** Bottom-left **Virtual Thumbstick** (full 360° analog speed)
- **Camera Look / Zoom:** **Swipe / Drag** anywhere on viewport; two-finger **Pinch** to zoom
- **Actions:** On-screen **JUMP**, **DASH**, **SABER**, **ROLL**, **BLOCK**, **RIDE THE WHEEL / HOP OFF**, **HELP** (Pause), **SOUND**, and **SKIP** (hold)

---

## Pause Menu & Save / Cache Management

Press `Esc`, `H`, `Start`, or tap **HELP** to open the Pause Menu:
- **Resume / Sound On-Off**
- **Free Roam: Online (P2P) / Solo** *(available in Free Mode)* — Immediately toggles P2P connectivity without restarting.
- **Restart Level** *(confirm with 2nd press within 3s)*
- **Clear Cache (Keeps Save)** *(confirm with 2nd press within 3s)* — Unregisters Service Workers, wipes `CacheStorage` buckets, fetches `./version.json`, and reloads with cache-busting parameters while **preserving** your `localStorage` save (checkpoint, Mom-defeated flag, Tendy Wendies `TW`, and preferences).
- **Clear Save** *(confirm with 2nd press within 3s)* — Erases all saved progress and returns to Level 1.

---

## URL Parameters & Local Testing

| URL Query | Effect |
| :--- | :--- |
| `?free_roam=1` | Launches directly into **Free Mode: Cedar Rapids**. |
| `?lexie_battle=1` | Jumps directly into the **Turn-Based 5-Hero RPG Lexie Battle** for testing. |
| `?free_roam=1&mp=off` | Starts Free Mode in **Solo** with zero network sockets. |
| `?free_roam=1&mp=tabs` | Uses `BroadcastChannel` across tabs/windows of the same browser. |
| `&mp_room=XYZ` | Uses a custom alphanumeric room name (`<= 12` chars) instead of `MAIN`. |
| `?free_roam=1&mp=rtc` | Opens manual copy/paste WebRTC invite panel. |
| `&mp_stun=stun:host:port` | Appends a custom STUN server URL. |
| `&mp_trackers=wss://...` | Overrides default public WebTorrent WebSocket tracker list (comma-separated). |
