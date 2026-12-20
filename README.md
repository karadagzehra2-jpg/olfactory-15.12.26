# Olfactory Systems — Perceptual santralistanbul

Zehra Karadağ · Istanbul Bilgi University · Experimental Workshop

The scents of eight plants in front of the Gastronomy building, mapped through a perception survey onto the real santralistanbul campus model. Each scent becomes an enterable molecule room built from its molecular skeleton (ring · chain · bridge) and the perception answers, reached through the scent's own currents. Bilingual (TR / EN).

**Live page:** https://karadagzehra2-jpg.github.io/olfactory-15.12.26/

## The experience
The link opens straight into the space: an abstract santralistanbul (the real campus model as a point cloud) in front of the Gastronomy building. The research presentation is one button away (*Open presentation*).
- **Walking is the main way of moving.** On campus you walk (W/S, A/D, thumb + index pinch). You do not fly by yourself: flight is what a scent does to you — its vortex lifts you, and inside its molecule each chamber moves your body in its own way. **L** (or *Land*) always brings you back to the ground. The campus model itself never moves.
- **Molecule rooms.** Each scent's metaball molecule (built from the research bonding units: ring · chain · bridge) floats above its own scent field and is hollow: atoms are chambers, bonds are tunnels, and the surface has pores. Everything is set by rules, nothing is random:
  placement ← the weighted centre of the scent's field, carried 6 m downwind, molecules pushed apart until they no longer touch · orientation ← wind direction and open/closed space (Q4: closed stands up, open lies down) · chamber size ← intensity (Q1) · tunnel width ← pleasantness (Q2; unpleasant scents pinch their tunnels) · end chambers drift away ← low familiarity (Q3) · pores open outward from each chamber: 2 for an open answer, 1 in between, none for closed (Q4) · deformation ← geometry answer (Q6) · breathing walls and contour bands ← atmosphere words (Q7).
- **Each chamber is one person's perception.** In the shared perception the chambers of a molecule, taken in angular order, belong to P1…P7 (each labelled inside); that person's answers size their chamber, open its pores and set what the chamber does to your body: *held* (closed space: slow, suspended, a slow rise and fall), *swim* (fluid: the tunnel's current carries you on), *fly* (open or light: weightless and fast), *climb* (sharp/rhythmic or unfamiliar: gravity returns, you climb the walls), *bounce* (dynamic: the floor throws you up in its rhythm). Space / C (right / left hand thumb + middle pinch) move you up and down inside. Memories (Q5) hang inside their owner's chamber. Choosing one person (stones or buttons) rebuilds every molecule from that person's answers only.
- **Discovery inside:** each chamber is dark until you enter it; then that person's perception opens as the chamber's air — particle amount ← their intensity (Q1), warm & steady or cold & flickering light ← pleasantness (Q2), crisp or blurred ← familiarity (Q3), particle shape ← geometry answer (Q6, crossmodal correspondence), motion ← atmosphere words (Q7). The panel counts the opened perceptions (e.g. 3/7); once all are open it shows where the people agreed and where they differed (research A: no average, each perception is its own space).
- **Doors between scents:** every molecule has rings leading to the scents it meets on campus (territory overlaps → hybrid rule). Entering one carries you along the light thread, through the hybrid molecule where the two scents meet, straight into the next scent's molecule — you move from scent to scent without falling back to the ground.
- **Entering and leaving:** each plant has its scent's **vortex**; walk into it and keep going for a moment and it draws you up its spiral into the molecule (pull speed ← intensity Q1, shaking ← unpleasantness Q2, a pause in its rings ← closed space Q4). To leave, press L or keep moving into a wall: the vortex takes you back down and sets you on the ground beside the plant. Every ride ends either inside a chamber or standing on the ground.
- **Why vortices instead of rods:** in the air a smell is not a set of posts but a plume carried by the wind; the rods became the scent's own vortex (its way up into the molecule) and the ribbons on the ground that show where each scent spreads with the wind.
- **Combinations:** where two scent fields meet a hybrid molecule forms by the chosen rule (Fusion · Interference · Weave), tied by light threads to both molecules; the sounds combine the same way.
- **Sound:** every scent has its own sound; you hear each as strongly as its field is where you stand; inside a molecule its own sound takes over.
- **Graphic language:** the campus exists only as points, like a LiDAR survey of the real model: façades as horizontal scan lines, roofs and ground as regular rows, no surfaces or outlines. Every point is a small shaded sphere in pale ice white that trembles in place without ever dispersing — harder where a scent is strong, and there it also takes the scent's colour; translucent molecules glowing at their edges; contour lines of each scent field on the ground, light currents, point-cloud people for scale (1.70 m), plant names above each plant.
- **Bond** buttons (Real · Ring · Chain · Bridge) rebuild every molecule with another bonding type while keeping its own data.
- **Seven perceptions:** Shared (all seven) · P1–P3 survey participants · P4–P7 personas; stones near the nearest plant (stand on one for a moment) or the buttons.

### Participants and personas
Each person has a name that says how they smell, taken from their answers (shown in the menu with a one-line reason): **Remembering Nose** (P1, a memory for 4 of 8 scents) · **Calm Nose** (P2, finds the scents most pleasant and familiar) · **Distant Nose** (P3, least pleasant, few memories) · **Accustomed Nose** (P4 persona, works in a kitchen) · **Sensitive Nose** (P5 persona, scents tire them) · **Earth Nose** (P6 persona, grew up with these plants) · **Stranger Nose** (P7 persona, city-raised, does not know the plants).
P1–P3 are the three real survey participants. **P4–P7 are personas**: four constructed respondents who answer the same seven questions from a coherent background (gastronomy student who works in a kitchen · scent-sensitive person with migraine · landscape student raised in an Aegean village · engineering student raised in a city flat). They are marked as personas everywhere in the experience (dashed buttons, "persona" stones and labels). The research findings in the presentation are computed from the three real participants only. Persona answers keep one rule of the survey data: no memory without familiarity ≥ 4. When new participants are surveyed, their answers replace the persona entries in the source (`PERSONA` in base.html).

## Quest 3 (WebXR)
Open the live page in the **Quest Browser** (HTTPS) → section 06 · VR → **VR**.

| Input | Action |
|---|---|
| Thumb + index pinch | walk where you look |
| Thumb + ring pinch | turn left |
| Thumb + middle pinch | inside a molecule: right hand up, left hand down |
| Thumb + pinky pinch | turn right |
| Panel in front of you, below your gaze (touch) | shared / P1–P3 / P4–P7 (persona) perception · land · real ↔ perceived |

Desktop: drag to look, W/S walk (inside a molecule: move where you look), A/D turn, Space/C up/down inside a molecule, L land, Shift faster, R reset, ⚙ Settings: overview, model 1:70, real ↔ perceived, wind, meeting rule, bond; **Start Camera** lets you walk with the same pinches in front of your webcam (MediaPipe).

Buttons: Enter VR, Start Camera, Stop Camera, Reset Position. Debug panel: XR session, hand tracking, active pinch, forward speed, rotation speed, scale, FPS.

## 1:70 scale — how it is applied
- Scale ratio `1 / 70`, reference person 1.70 m, eye height 1.60 m → `1.60 / 70 ≈ 0.02286` model units.
- The design is held as a **1:70 model** (`MODEL = 1/70`) inside a **root** group shown at `×70`, so for the visitor 1 scene unit = 1 m.
- The WebXR head pose (position and rotation) is used **as measured by Quest 3, in real metres**; it is never multiplied by 1/70, and eye height is never forced to a fixed value. Walking and turning move a rig (the "dolly") around the tracked head, so your real head movement is always preserved.
- **1:70 model** (panel or button) sets the root to `×1` and places the model in front of you at table height: you look at the 1:70 model at its real size.
- On the desktop (no headset) the eye is placed at 1.60 m.

## Gesture engine (same for Quest 3 and webcam)
Points used: wrist, middle knuckle, thumb tip, index tip, ring tip, pinky tip — from **WebXR joint poses** on Quest 3 and from **MediaPipe Hand Landmarker** (landmarks 0, 9, 4, 8, 16, 20) on the desktop.
Each thumb-to-finger distance is divided by the wrist → middle-knuckle length (hand-size normalised). Hysteresis: pinch on below **0.22**, off above **0.32**. Priority when several pinches are on: **walk > right > left**. A lost hand releases its gestures, so movement stops. Speed 1.2–1.3 m/s, turn 40°/s, both multiplied by frame time (frame-rate independent).

## Publish with GitHub Pages
1. Create a public repository and upload `index.html` and `README.md` (no build step, no server; libraries load from fixed-version CDN links).
2. Settings → Pages → Branch `main`, folder `/ (root)` → Save. After 1–2 minutes the page is live over HTTPS.

## Test on Quest 3
1. Make sure hand tracking is switched on in the Quest settings.
2. Open the live link in the **Quest Browser**, go to the 3D view and press the VR button.
3. Put the controllers down; pinch thumb + index to walk, thumb + pinky to turn right, thumb + ring to turn left; release to stop. If no hands are seen after 6 s the debug panel says so (controllers still work).

**Status:** tested in desktop Chrome (headless, WebGL software rendering): entering through a plant's plume, moving between chambers, leaving through the membrane, switching perceptions and bond types, no page errors. Not yet tested on a real Quest 3.



## Sunum
Sunumdaki çizimler (moleküler gramerler, form üretimi, yedi algı, hibritler, plan ve kesit, kapak) `src/rooms2d.js` ile deneyimdeki kuralların aynısından hesaplanıyor; deneyimde gezdiğin mekân ile sunumdaki çizim aynı.

## Update · 20 December 2026
**1 · Real molecules (presentation 02 · "Real molecules, real spaces").** With the bond type *Real* (default) every molecule room is the 3D skeleton of the plant's dominant scent molecule: 1,8-cineole (rosemary · sage · bay), α-pinene (pine), limonene (citrus), geraniol (rose geranium), cis-3-hexenal (grass), benzyl isothiocyanate (garden cress). Heavy atoms (C, O, N, S) are chambers, bonds are tunnels. Coordinates were embedded with real bond lengths (C–C 1.54 Å, C=C 1.34, aromatic 1.39, C–O 1.43, C=O 1.21, C–N 1.47, C=S 1.56) and angles (sp³ 109.5°, sp² 120°, cyclobutane 88°, N=C=S ≈ linear); max bond error 0.03 Å. One C–C bond = one grammar unit; the room scales it to 6.4–8 m. The atom the scent comes from (O, N, S) is a warm-lit chamber named inside (ether bridge · alcohol –OH · aldehyde C=O · isothiocyanate N=C=S); the room label shows the molecule and formula. All perception rules (Q1–Q7, chambers = people, pores, memories) are unchanged. Rosemary, sage and bay share the same cineole skeleton (the research's shared cineole core); secondary constituents are not added. The *Ring · Chain · Bridge* bond types still show the grammar units.

**2 · Scent garden proposal (presentation 07 · "Scent garden: from the map to a design").** The same eight plants replanted in the courtyard in front of Gastronomy with the page's own advection–diffusion field model and the three real participants' averages, around a proposed 6 × 6 m seating terrace with a path ring and paths to the façade, north and south. Five rules: wind (pleasant scents upwind of the terrace for poyraz and lodos, sharp ones downwind), pleasantness Q2, enclosure Q4 (sage and bay by the façade), shared molecule (the cineole trio together), spacing ≥ 3 m. Positions were searched by simulated annealing (`garden.js`, not part of the page). Result, share of terrace cells with pleasant air > 0.35 and sharp air < 0.2 (wind-weighted poyraz 60 % · lodos 25 % · calm 15 %): today 22 % → proposal 100 %; sharp air on the terrace in lodos: today 100 % → proposal 0 %. In the experience **Garden: Today / Proposal** (bottom bar, **G** key, or the Quest panel button) replants the plants; fields, vortices and molecules are rebuilt and the terrace, benches and paths appear as points. The presentation's other drawings always show today's planting. The model is an approximate simulation; it should be checked with a scent walk on site.

Navigation and the vortices are unchanged.
