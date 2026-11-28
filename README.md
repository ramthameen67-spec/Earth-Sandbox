# 🌍 Earth Sandbox

A realistic 3D planet sandbox that runs in the browser. Edit the planet, rewrite its timeline, and watch everything react.

**Play online:** https://claude.ai/artifact/MF8dHnwKaaBDQjsijjnqCi
**Play offline:** open `earth-sandbox-standalone.html` in any modern browser. Nothing else is needed.

Landscape orientation is required. In portrait, the game asks you to rotate your device.

## Game modes
| Mode | What it does |
|---|---|
| Sandbox | Unlimited experimentation |
| Challenges | Seven objectives, one after another (snowball Earth, hothouse, waterworld, asteroid strikes, moons, population, eclipse) |
| Realistic | Real-world Earth values, with the planet info card open |
| Apocalypse | Disasters strike on their own; lives lost are counted |
| Solar System | Planets and labels in the sky, and the Space editor open |

## The interface
- **Top bar:** ☰ Menu, 🪐 Editor, ⏳ Timeline, ⚙️ Settings, ❔ Help, 📊 numbers, then pause / speed (0.1×–1000×) and undo / redo
- **Left:** live numbers (people, forests, temperature, sea level, CO₂, oxygen, pressure, Sun, Moon distance)
- **Right (scrolls):** 34 tools. Pick one, then tap the Earth
- **Bottom bar:** Planet, Timeline, Weather, Disasters, Space, Life, Terrain, Maps, Save
- **Planet info:** use the 🖱 tool and tap the Earth to see mass, radius, temperature, gravity, atmosphere, rotation, orbital speed and population

## Planet Editor
Temperature, atmosphere thickness, magnetic field and ocean height come first. Then mass, size, gravity, rotation, tilt, oxygen and CO₂.
Everything is linked: mass and size set gravity; gravity changes meteor speed and the Moon's orbit; low escape velocity makes the atmosphere leak; pressure, oxygen, temperature and CO₂ decide how many people can live.

## Space & astronomy
Distance from the Sun, orbit stretch, orbital speed, Sun size and temperature, solar activity, Moon on/off, Moon distance, custom moons, eclipses, comets, meteor showers, satellites. Move Earth closer and the temperature rises.

## Timeline (rewrite history)
Drag the time machine from 4.5 billion years ago to +10 billion years, or tap an event:
- **Earth forms:** molten Earth, then Theia crashes in, debris forms the young Moon
- **Dinosaurs, ice age, early civilization, industrial revolution, today**
- **Future:** +1,000 years, next ice age, +1 million years
- **Sun’s life:** it brightens, swells into a red giant that engulfs Earth, then explodes and leaves a white dwarf

Settings has switches for **Sun’s life** and for **Moon drift (3 cm per year)**.

## Disasters, weather and terrain
Asteroids, volcanoes, earthquakes, tsunamis, hurricanes, superstorms, tornadoes, floods, wildfires, landslides, avalanches, solar storms, drought, thunderstorms, rain, snow, blizzards, hail, sandstorms, fog, heatwaves and cold waves. Disasters follow real rules (tsunamis start at sea, hurricanes need warm ocean). Terrain tools create mountains, raise or lower land, and add or remove water.

## Looks
Real NASA Earth imagery, real clouds and city lights, ocean glint, cloud shadows, twilight scattering, a ray-marched aurora with curtains and red tops, a real Moon surface with phases, a starfield with the Milky Way, and science maps (temperature, elevation, ocean depth, climate zones, magnetic field lines).

## Easter egg
There is one hidden in space. Arm the ⚡ tool and look around.

## Not included yet
First-person camera, audio, country borders and roads, tides, ocean currents.

## Files
- `earth-sandbox-standalone.html`: the whole game in one offline file
- `earth-sandbox.html`: the same game, loading three.js from a CDN
- `README.md`: this file

## Credits
Built with [three.js](https://threejs.org/) r128. Earth imagery: NASA Blue Marble and Black Marble, via the three-globe and three.js example textures. Moon texture: three.js examples.
