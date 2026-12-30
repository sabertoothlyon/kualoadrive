# Kualoa Ranch Drive

![Kualoa Ranch Drive](assets/cover.svg)


A drivable 3D tour of Kualoa Ranch built on real map data.

- Auto tour, sound, quality settings, top view
- Find the truck, drive from here, on-screen controls
- Map data © OpenStreetMap contributors; land cover from USGS

Live: https://sabertoothlyon.github.io/kualoadrive/

Themes: Original, Vessel Ops, Pirate, Vice Sunset, Kualoa, and Plain — switchable in the corner picker, choice remembered on-device.

Themes: Vessel Ops is the default; Original, Pirate, Vice Sunset, Kualoa, and Plain are selectable in the corner picker.

Forest-realism workover: ~180k instanced trees (procedural species incl. ironwood, mossy bases, wind sway), branched-blade grass along roads/field edges, slope-based Koʻolau rock faces with strata, wet streaks and talus boulders, time-of-day cycle (dawn/day/golden/dusk/night/auto), trade-wind shower and heavy-mist weather driving the same wind as the vegetation, and night building/headlights. Quality toggle gates grass/far-tree density, rain, shadows and reflections for phones.

Easter egg: a rigged T. rex patrols the Jurassic Park log. Model: "low-poly t-rex" (Blend #87231) from [Blend Swap](https://www.blendswap.com/blends/view/87231), [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/), marked Fan Art / non-commercial; converted from .blend to GLB with authored Walk/Idle clips. GLTFLoader vendored in `assets/` (Three.js, MIT).

Animation pass: herd shader counter-pitches hips against the graze with lagged tail/head sway; flying and swimming wildlife bank into their circles with flap/glide easing and body counter-pitch; ground walkers lean into turns while heads counter-rotate; the T. rex eases into a brief idle pause each lap (walk/idle crossfade, stride rate warped to ground speed, lean into the turn); the horse counter-rolls against its gait and leans with the turn.

Deformable ground: persistent tire trails on dirt roads and off-road earth — two dark rut ribbons stamped behind the wheels into one preallocated ring buffer (900 segments, ~2.2 km, oldest overwritten, fading out over ~90 s or ~45 s in a shower), plus a pooled 240-point dust/mud-spray system. Surface wetness (trade shower, mist, low forest valley floor, off-road earth) widens and darkens the ruts, throws mud spray instead of dust, and adds real drag: manual top speed drops up to 30% and auto-tour cruise up to 35% in saturated mud. Paved roads take no trail. Toggle with "Trails: on/off" in the options bar (☰ on phones); choice remembered on-device. Own lightweight technique inspired by GroundsJS (Apache-2.0); no code copied.
