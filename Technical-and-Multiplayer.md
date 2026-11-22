# Technical Architecture, P2P Networking & Contributing

## Tech Stack

- **Engine:** Rust + **Bevy 0.15** (`webgl2`, `bevy_gltf`, `bevy_pbr`, `bevy_ui`)
- **Web Packaging:** `trunk` + `wasm-bindgen` deploying static artifacts from `dist/web/` to GitHub Pages
- **3D & Media Pipelines:**
  - Blender PBR `.glb` models: `blender --background --python blender/build_tendy_quest_assets.py`
  - Stereo audio & SFX: `python3 blender/build_tendy_quest_audio.py`
  - README graphics: `python3 blender/build_readme_graphics.py`
- **WebAudio Synth:** Real-time procedural 142 BPM metal boss theme, 156 BPM JRPG Lexie boss theme, and horror Foley synthesized directly in [`rust/index.html`](https://github.com/sircharlesxx/tendy-quest/blob/main/rust/index.html).

### Building Locally

```bash
rustup target add wasm32-unknown-unknown
cargo install trunk
cd rust
trunk serve
```

Production release build:

```bash
cd rust
trunk build --release --public-url ./ --dist ../dist/web
```

---

## Mobile Cache-Busting & Auto-Updates

Static GitHub Pages deploys can be aggressively cached by mobile browsers. Tendy Quest solves this with three layers:
1. **CI Build Stamping:** `.github/workflows/deploy-pages.yml` writes the 8-character commit SHA into `dist/web/version.json` (`{"v":"<sha>"}`) and `<meta name="tq-build">` in `dist/web/index.html`.
2. **Inline `<head>` Updater:** On load and `pageshow` (bfcache restore), it fetches `./version.json` with `cache: "no-store"`. If a newer SHA is detected, it unregisters Service Workers, deletes `CacheStorage` buckets, and reloads once with `?_v=<sha>` (guarded by `sessionStorage.tq_reloaded_v`). Backgrounded tabs show a non-intrusive `#tq-update-banner` on `visibilitychange`.
3. **Manual Clear Cache:** Pause Menu → **`CLEAR CACHE (KEEPS SAVE)`** wipes Service Workers and `CacheStorage` while preserving `localStorage` saves.

---

## Zero-Server P2P WebRTC Mesh (`meshTransport`)

Multiplayer runs across the entire game with **zero self-hosted backend servers**:

### 1. Multi-Relay Discovery (WebTorrent + MQTT over WSS)
- **Shards:** Every room maps to a deterministic **20-byte** `info_hash` (`TQCR1-MAIN____-S0000`, `TQCR1-MAIN____-S0100`, ..., up to Shard 16).
- **Relays:** Connects in parallel to **3 public WebTorrent WSS trackers** (`wss://tracker.openwebtorrent.com`, `wss://tracker.webtorrent.dev`, `wss://tracker.files.fm:7073/announce`) **plus** a pure-JS **MQTT 3.1.1 over WSS** client (`wss://broker.emqx.io:8084/mqtt`, topic `tendy-quest/v1/<info_hash>`), using public STUN servers (`stun.l.google.com:19302`, `stun1.l.google.com:19302`, `stun.cloudflare.com:3478`).
- **Offer Pool & Collision Avoidance:**
  - Single-flight `prepareOfferPool(3)` keeps up to 3 ICE-gathered SDP offers ready.
  - Rotates offer order across trackers (`rot = idx % ready.length`), hashes MQTT broadcast offer selection by `myPeerId`, resolves simultaneous glare deterministically (`myPeerId < peer_id` remains offerer), protects `< 4.5 s` in-flight answers from duplicate cross-tracker offers, prunes stalled half-open links at `10 s` and unanswered offers at `45 s`, and overflows to the next shard on `T_FULL` or `incomplete >= 5` after `16 s`.

### 2. RTT Probing, Anchor Election & 1-Hop NAT Bridging
- Peers exchange `T_PING` / `T_PONG` every `2.5 s` (5-sample median `rttMs`) and gossip connectivity via `T_META`.
- After a `2 s` warmup, if two peers cannot connect directly over WebRTC, `maybeBridgePacket` forwards **1-hop bridged** packets (`VER_BRIDGED = 129`, `TTL = 1`) through the lowest **25 ms-bucketed** combined-RTT mutual peer.

### 3. Scene Isolation (`scene_id`)
- `0` is reserved for menus, cutscenes, and legacy cached clients.
- `1 = Level 1 (Playing)`, `2 = MomBoss`, `3 = CityPlay`, `4 = CasinoPlay`.
- `net.rs` hides any remote avatar where `scene_id == 0` or `scene_id != local_scene_id`, preventing cross-level or legacy floating ghosts.

### 4. Binary Wire Protocol (Max 64 Bytes)
Every packet begins with a 12-byte little-endian header: `[version (u8), type (u8), seq (u16), senderId (u32), clockMs (u32)]`:
- `T_STATE` (44 B, ~15 Hz on unordered `st` channel): position, quaternion, velocity, scale, mode, flags, action, `charId` (withheld while `charLocked == false`).
- `T_HELLO` / `T_BYE` / `T_FULL` (12 B)
- `T_EVENT` (20 B, reliable `ev` channel): `1` scooter trick, `2` beer, `3` enter Mom boss, `4` Mom damage, `5` crew unlock, `6` casino warp all, `7` Lexie RPG battle.
- `T_PING` / `T_PONG` (16 B)
- `T_META` (36 B): `charId`, `metaFlags` (`touch`, `veteran`, `roomFull`, `charLocked`, `sceneId`, `level1Ready`), `avgRttMs`, `directCount`, `claimAgeSec`, and `3 × (peerId + peerRttMs)`.

### 5. Safety & Privacy
- Strict bounds/NaN/enum/rate-limit (`35 msg/s`, burst `40`) validation in JS and Rust, plus `conn.boundId` anti-spoofing.
- No custom text chat or usernames.
- Direct WebRTC exposes your IP address to peers in the same shard; switch to **Solo** in Free Mode or launch with `?mp=off` to disable sockets completely.
