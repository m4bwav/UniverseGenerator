---
title: "Planet looks: haze, scale height and biome spreading from a planet generator thread"
kind: note
status: active
date: 2026-12-14
verified: 2026-12-14
stale_after: 2027-06-14
tags: [galaxy-kb, sources, sky-view, atmosphere, surface-map, biomes, rendering-hints]
summary: "read when designing sky-view or any rendering hint for a planet: what to vary per planet so skies differ without looking cartoony, scale height from data the generator already has, and how one game spreads biomes on a planet grid"
---

<!-- harvestwright: 1yhf9c0 https://www.reddit.com/r/proceduralgeneration/comments/1yhf9c0/trying_to_add_more_variance_to_my_planet_generator/ tier - 2026-12-14 -->

# Planet looks from a planet generator thread

Read 2026-12-14 for a technique harvest: the r/proceduralgeneration post "Trying to add more variance to my planet generator" (2026-12-10, a game in development that lands on generated planets) and its 28 comments, read from the Arctic Shift archive. Also read on GitHub: the README and `AtmosphereParameters.ts` of `@takram/three-atmosphere` 0.19.1 (MIT). Scale heights were checked against NASA's planetary fact sheets. These are a practitioner's reports, not measurements.

## 1. Source table

| Source | Kind | URL | Feature keys | What it does |
|---|---|---|---|---|
| r/proceduralgeneration planet generator (2026-12) | game in development (Reddit post) | https://www.reddit.com/r/proceduralgeneration/comments/1yhf9c0/trying_to_add_more_variance_to_my_planet_generator/ | surface-map, biomes | Hand-made heightmaps are spread over the planet by a barebones wave function collapse on an irregular grid. A few cells are pre-collapsed, weighted by a random per-landscape share, and the solver fills the rest. The grid subdivides as the camera nears, and the coarse weights are handed down so borders stay put. Biomes, each with its own colour gradient, are spread by a second, independent WFC. Planets are at most 1500 km in radius, a design choice. |
| r/proceduralgeneration planet generator thread, atmosphere reply | practitioner tip | https://www.reddit.com/r/proceduralgeneration/comments/1yhf9c0/trying_to_add_more_variance_to_my_planet_generator/ | sky-view, atmosphere | To vary skies without a cartoony look, keep Rayleigh near Earth's values and vary the haze: Mie density and colour, and each planet's scale height. Thick, warm Mie reads like Mars or Titan. A short scale height makes the sky go dark quickly with altitude. |
| @takram/three-atmosphere | library (MIT) | https://github.com/takram-design-engineering/three-geospatial/tree/main/packages/atmosphere | sky-view | Bruneton's precomputed scattering for three.js. Its parameters are per-channel Rayleigh scattering, Mie scattering and extinction, the Mie phase g, and an exponential density with a scale height for each. Its README says it is effectively limited to Earth's atmosphere and points at Hillaire's 2020 technique for other planets. |

## 2. What it means here

- `sky-view` (status 1.x) is the natural home: what the sky looks like from the surface. The planet record already holds what a renderer needs for a first-order sky: surface `Temperature` (K), `Gravity` (in g), and `Atmosphere.Pressure` and `Atmosphere.Gases`. Each gas's molecular mass is in its doc comment.
- Scale height H = R T / (M g), with R = 8.314 J/(mol K), M the mean molar mass in kg/mol and g = Gravity x 9.81 m/s^2. It needs only + - * /, so it fits the DMath rule. Earth (288 K, 0.029, 1 g) gives 8.4 km, Mars (210 K, 0.0433, 0.378 g) 10.9 km, Venus (737 K, 0.0434, 0.904 g) 15.9 km. NASA's fact sheets list 8.5, 11.0 and 15.9 km.
- Haze is already named in prose (`Atmosphere.Why`, story tags such as "a thick haze", "global dust storms", "an orange haze" on moons). A renderer hint would be a small number or class for haze density and a haze tint, derived from the same conditions, so the text and the picture agree.
- Not built. A new field means a new golden file under the seed promise. Field names, units and whether hints belong in core or in the Exports add-on are the maintainer's call.
- The biome method needs a surface grid, and this library has none (`surface-map` and `biomes` stay as they are). The pre-collapse-by-share idea was built and measured in mapwright's `gen wfc --share` instead.
