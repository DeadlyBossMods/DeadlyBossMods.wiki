================================================================================
WoW: Forever Beta — Apple Silicon Metal
Open bugs after 1.60.1.69977 (visual + submit/perf)
================================================================================

Product:        World of Warcraft: Forever Beta
Builds:         1.60.1.69977 (primary); colour corruption also on 69893 / 69913
API:            Metal, native ARM64
Related thread: https://us.forums.blizzard.com/en/wow/t/mac-8-different-graphics-bugs-each-isolated-to-one-setting-%E2%80%94-with-repro-steps-for-each/2354050/118
                (Bloodyniku / Ethereal-2530615 from reply #118 onward)

Hardware used in the reports below
  A) Mac Studio (2025), M4 Max, 128 GB, macOS 26.7 (25G229)     — Bloodyniku
  B) MacBook Pro, M5 Max, macOS 27.0, 3634x2044 @ 120 Hz        — this ticket / Metal HUD
  Also reproduced across M-series by other posters (M4 Pro, M5 Pro, etc.)

Retail 12.1 on the same M-series machines does not show these faults.


--------------------------------------------------------------------------------
DO NOT RE-INVESTIGATE — confirmed fixed on 1.60.1.69977 (#118)
--------------------------------------------------------------------------------
  • Fault 4  Secondary Lighting > Fair  → GPU hang / WindowServer watchdog / kernel panic
  • Fault 3  Optional GPU Features ON   → hard horizontal colour bands
  • Fault 1/2 as TRIGGERS               → Triple Buffering ON and Advanced Work Submit ON
                                          no longer independently cause the old “turn this
                                          off or the world goes green” path
  • All four Compatibility Settings can stay enabled on the M4 Max Studio test machine
  • Fault 5 (black foliage above Shadow Quality Low) was marked fixed on that Studio.
    Other hardware still reports it after 69977 — see OPEN #2. Treat as hardware-variable,
    not as a closed item for every Mac.


--------------------------------------------------------------------------------
OPEN 1 — Colour corruption of the world render (still present on 69977)
--------------------------------------------------------------------------------
Severity: High (world looks wrong in every zone; UI is fine)

What it is
  Two failures at once, not a single “green filter”:
    • One colour channel is pinned at 0 regardless of surface brightness
    • A second channel is attenuated
    • Which channel fails changes BETWEEN sessions (so reports of magenta / green /
      yellow / cyan / red are the same bug with a different dead channel)

  483 Digital Color Meter / lossless-framebuffer samples, one session (#118):
                  median   max    % exactly 0    corr. vs surface brightness
        R            0      9        84%                 0.04
        G           30     69         —                   —
        B            6     23        15%                 0.48

  Red was on the floor no matter how bright the surface. Blue tracked brightness
  weakly. Green was intact. Next session the dead channel was different.

Where it lives
  World 3D only. Same frame, same GPU, same present:

        3D viewport max blue = 34   (road 21, facade 27, lit wall 34, foliage 27)
        UI same frame               mana bar 240, minimap 249, icons 254, text 252

  Rules out swapchain, final composite, colour profile, and gamma — those would
  take the UI with them.

  Present in:
    • brand-new character
    • a zone never previously loaded
    • the new-character intro cinematic (before Enter World)
    • instances and interiors (Ironforge, Deeprun Tram) — not an outdoor-only lighting bug

  Absent in:
    • the 2D loading screen immediately before that cinematic (158,953 lit pixels,
      zero exact-zero channels)

  Boundary is sharp: 2D loading screen clean → 3D cinematic corrupted, seconds apart.

Light added on top is intact
  Volumetric light and Secondary Lighting add roughly R+50, G+15, B+15 and the
  residual corruption shrinks as local luminance rises (12.6% green-dominant at
  lum 25–40, 0.1% at lum 100+). Inference: the base term is scaled down; later
  light is not.

  Corrupted REGION is locked to world geometry, not the screen (Ironforge wall,
  two camera angles: world-space fit error −2.7 px vs screen-space −12.7 px).

What does not clear it
  Zone load, instance load, most gxRestart attempts (one clear took 11 tries),
  settings changes, going indoors. Once, at 7:25 server time, it partially
  self-corrected with no input — still blue-starved afterwards.

What does not cause it (controlled)
  Time of day, screen contents at gxRestart, Texture Resolution, Projected
  Textures off, outdoor lighting, volumetric light (masks, does not cause).

Trap for testers
  Zone palette hides or mimics the fault. Tirisfal’s green-grey hides a green
  cast. Durotar’s orange hides red-dominant corruption. Measure a known colour
  (UI control in the same frame, or Digital Color Meter on lossless PNG).
  Video encodes are useless — 4:2:0 chroma destroys the channel values.

Repro
  1. Enter world on Apple Silicon Metal, any zone.
  2. Take a lossless screenshot.
  3. Compare world pixels vs UI pixels in the same frame with Digital Color Meter.
  4. If one channel is ~0 on stone/terrain and UI is 240+, this is the bug.


--------------------------------------------------------------------------------
OPEN 2 — Shadow Quality > Low breaks translucency / alpha paths
--------------------------------------------------------------------------------
Likely one subsystem, three visible symptoms. Hypothesis from #136 (marked as
hypothesis there; measurements are not).

  Shared shape: affected pixels are exactly (0,0,0), not “dark.”
  Opaque terrain / shoreline doodads in the same frames are untouched.

2a. Volumetric light disappears  (Fault 7, confirmed still open in #118)
    Fair through Ultra: volumetric light stops drawing. Low is the only setting
    that draws it. gxRestart does not restore it. Mean luminance 44.2 vs 151.9.

2b. Water surface goes solid black  (Fault 10, #123)
    Loch Modan 59.66, 22.09. 97–99% of lake-surface pixels exactly (0,0,0).
    345,256 px / 22.7% of the frame at literal zero. Shore doodad in the same
    frame is fine.

    Two triggers, neither undone by setting Low again:
      • Change Shadow Quality in either direction (Low→Ultra, Ultra→Low, Low→Fair)
      • Walk into the water (one foot in the shallows; camera still above the surface)

    Low + /console gxRestart clears it. Relaunch while still set above Low comes
    back black (expected). Cache/ and WTF/ moves do nothing — not stale on-disk
    shaders.

    Distinct from foliage: foliage (when present) repairs the instant you set Low.
    Water stays ~99% black until the renderer is rebuilt.

2c. Character models render as pure black silhouettes  (Fault 11, #136)
    On a zeppelin, push camera toward a character: at one distance it flips to a
    solid black silhouette. Wheel back and it flips back. On demand, <1 s.

        normal      1,310 px at (0,0,0)     0.13%
        silhouette  339,576 px at (0,0,0)  30.78%   (259×)

    Same during character streaming in a hub (44–45% exact zeros on the loading
    figure; cobble and a nearby pet in the same frame = 0.0%).

    Does NOT reproduce with the same camera-distance test inside Undercity
    (proper alpha fade there). Moving-transport case — Deeprun Tram was also
    the site of an earlier hard wedge. Worth looking at objects parented to a
    moving transform.

2d. Foliage as flat black silhouettes
    Marked fixed on M4 Max Studio in #118. Still reported on M4 Pro / M5 Pro
    after 69977 when Shadow Quality > Low. Check per GPU.

Hypothesis to confirm or kill (#136)
  Fade / transparency / shadow-sampling on translucent or alpha-tested surfaces
  is wrong above Shadow Quality Low.
  Strongest A/B: silhouette flip on the zeppelin at Shadow Quality Low vs Fair.
  If the flip dies at Low and returns above it, the three black-surface faults
  are one path.

Does NOT cover colour corruption (Open 1). That hits opaque stone, is
channel-selective, and is already present in the intro cinematic at Shadow Low.


--------------------------------------------------------------------------------
OPEN 3 — Culling mismatch: pets stay when owner is culled (Fault 12)
--------------------------------------------------------------------------------
When a character is culled at distance, the pet remains. Two culling paths
disagree. Minor visually; useful as a renderer-state clue.


--------------------------------------------------------------------------------
OPEN 4 — Mining-node depletion freezes the client 10–15 s (Fault 13)
--------------------------------------------------------------------------------
Final hit that despawns Copper / Tin / Iron: hard freeze 10–15 s, then recovers.
Not a crash.

  Happens: Copper, Tin, Iron; Human and Skyborne.
  Does not: herbalism nodes, quest collection nodes.

Same shape as earlier GPU stalls (main thread waiting on a command buffer),
just under the 120 s WindowServer watchdog.


--------------------------------------------------------------------------------
OPEN 5 — Metal submit path: too many passes + compute dominates the frame
--------------------------------------------------------------------------------
Severity: High (M5 Max locked at ~30 FPS in empty Elwynn; Retail on the same
chip is many times faster. This is not “the scene is expensive.”)

Apple Metal Performance HUD, M5 Max, Elwynn courtyard, two wolves, 3634×2044,
1.0x, 120 Hz, Game Mode Off, Composited:

  Insight printed by Metal itself:
    "Detected high number of render passes with similar attachments.
     Render passes are expensive on Apple GPUs, consider merging them
     or adopting color attachment mapping."

  Also:
    "LSSupportsGameMode key not found in Info.plist.
     This key will become required to be eligible for Game Mode
     in a future OS release."

  Timing (rolling):
        FPS              30.01   [5.00 – 120.00]
        GPU              56.16ms [11.04 – 210.05]
        Present delay    39.60ms [12.81 – 198.09]
        Frame interval   33.33ms [8.33 – 200.00]

  Encode counts, last frame:
        Command buffers          39     35.12 ms CPU
        Render encoders          96     25.82 ms CPU
        Compute encoders          9     27.28 ms CPU
        Blit encoders             8     14.81 ms CPU
        Compiled shaders          0      0.00 ms     ← not a hitch-compile frame

  Encoder GPU breakdown:
        Vertex     8.12 ms    24.37%
        Fragment  14.48 ms    43.46%     ← raster of this view is ~14 ms
        Compute   35.44 ms   106.35%     ← this is the frame
        Blit       2.01 ms     6.03%
        Encoder GPU total     47.62 ms

Read of those numbers
  Fragment ~14 ms at this resolution is plausible. Compute 35 ms (106% of
  encoder GPU) in empty Elwynn is not. GPU time and present delay both exceed
  the 33 ms interval, so frames are queued and presents are late.

  96 render encoders / 39 command buffers for this view is the pass-splitting
  Metal already flagged. Each encoder is a pass boundary on TBDR.

Related client differences vs Retail on the same M5 Max
  (from the IOGPUFamily deadlock report, same chip family)
        Retail 12.1.0.69814          Forever beta
        Disabled Settings: None      Disabled Settings: LOW_LATENCY_CBS
        GxLowLatencyMode: BuiltIn    GxLowLatencyMode: None

  Client CVar help: with low-latency callbacks off, a GPU→CPU readback
  “always takes the max GPU frame latency” (blocking wait on a command buffer).
  That is the same wait that deadlocks Enter World on some M5 Max builds
  (`[_MTLCommandBuffer waitUntilCompleted]` vs IOGPUFamily submit).

  Community overlay workaround (volume HUD / dummy NSWindow over the client)
  jumps mid-30s → ~80 FPS without touching the game. That is present / focus /
  compositor policy, not fill rate. Matches HUD: Composited, Game Mode Off.

What to look at in code
  1. Why ~100 compatible render passes are not merged (Metal 4 attachment mapping
     or a single encoder).
  2. What compute work is 35 ms in Elwynn (GI / Secondary Lighting / Compute
     Effects / volume fog are the first suspects).
  3. Why LOW_LATENCY_CBS is disabled on hardware where Retail enables it.
  4. Add LSSupportsGameMode to the Mac Info.plist so Game Mode can actually arm.
  5. MTLDevice isLowPower is true on every Apple GPU (they are all integrated).
     Graphics dropdown shows “Apple M5 Max (Low Power)” / “Apple M4 Max (Low Power)”
     with no other choice. If any renderer branch keys off isLowPower, every Mac
     is permanently on that path and nobody internally can leave it.


--------------------------------------------------------------------------------
OPEN 6 — GPU advertised as “(Low Power)” on every Apple Silicon SKU
--------------------------------------------------------------------------------
Metal isLowPower == true for all integrated GPUs. The dropdown has no discrete
alternative. If gx picks conservative queues, reduced precision, different
work-submit, or a different lighting path from that flag, the Apple Silicon
path and the “low power” path are the same code. Cheap to grep. Impossible
for players to A/B.


--------------------------------------------------------------------------------
Suggested owner split
--------------------------------------------------------------------------------
  Lighting / GI / shadows / translucency     Open 1, 2
  Culling                                    Open 3
  Resource / node despawn / GPU readback     Open 4, and the waitUntilCompleted path
  Metal backend (encoders, callbacks, plist) Open 5, 6


--------------------------------------------------------------------------------
Minimal repro matrix for graphics
--------------------------------------------------------------------------------
  Colour corruption     any 3D view; lossless shot; compare world vs UI channels
  Volumetric light      Shadow Quality Low vs Fair, same camera, Dwarven District
  Black water           Loch Modan 59.66, 22.09; change Shadow Quality or walk in;
                        Low alone does not clear; Low + gxRestart does
  Black silhouette      zeppelin; mouse-wheel camera distance across the flip
  Mining hitch          last hit on Copper / Tin / Iron
  Pass explosion        Metal HUD insights on; stand still in Elwynn; read
                        Render Encoder count, Compute GPU ms, Present Delay


--------------------------------------------------------------------------------
Attachments available
--------------------------------------------------------------------------------
  Bloodyniku: lossless frames + Digital Color Meter samples for Open 1, 2, 11
              (offered in-thread to anyone at Blizzard)
  This ticket: Metal HUD screenshots
                Frame  ~6874   GPU 46.86 ms, present 42.43 ms, 78 render encoders
                Frame 12292    GPU 56.16 ms, present 39.60 ms, 96 render encoders,
                               Compute GPU 35.44 ms (106%), Metal insight overlay
================================================================================


<img width="3858" height="2324" alt="Screenshot 2026-09-23 at 12 34 22 AM" src="https://github.com/user-attachments/assets/1fab115e-60cc-437a-b2bf-e23e2f5b9ac1" />
