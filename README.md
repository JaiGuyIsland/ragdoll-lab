# Ragdoll Lab

A 2D physics ragdoll sandbox in a single HTML file. Drop test subjects into a dim chamber and do whatever you want to them: weapons, restraints, surgery tools, drugs and execution devices, with simulated blood, organs, bones, pain, shock and emotions.

> **Content warning:** graphic violence, gore, torture and death. This is meant for adults.

![The chamber](docs/chamber.jpg)

## Play

There's nothing to install or build.

- **On your computer:** download or clone the repo and open `index.html` in a modern browser (Firefox, Chrome, Edge or Safari).
- **On GitHub Pages:** in your repo go to **Settings → Pages**, set the source to the `main` branch, root folder, and save. After a minute the game is live at `https://<your-username>.github.io/<repo-name>/`.

Click once anywhere to turn the sound on (browsers block audio until you interact with the page).

## Features

**Physics and bodies**
- Verlet-physics ragdolls with joint limits, balance, walking, running, jumping in a natural arc, climbing, crawling and grabbing.
- Every person has their own name, voice, build (fat and muscle), temperament and relationships.
- Dismemberment, decapitation, broken bones, compound fractures and stumps showing skin, fat, muscle, bone and marrow.

**Injuries and medicine**
- Wounds open in layers (skin, fat, muscle, bone) depending on how deep they go. Bullets leave entry and exit wounds.
- Blood loss with stages, shock, pain, unconsciousness, cardiac arrest and CPR, drowning, choking, head trauma, burns, infection, gangrene and sepsis.
- Organs (brain, heart, lungs, liver, stomach, kidneys, intestines) that can be damaged, removed or spilled.
- Bruises that change color as they heal, swelling, and black eyes that can swell shut.
- NPCs treat each other with medical kits, tourniquets, stitches and the AED on the wall.

**Behaviour**
- Panic, fleeing, freezing, fainting, crying, grieving, begging, fighting back and ground fights.
- Stamina: running, fighting and struggling tire people out until they stop, gasping.
- Friends defend each other. Grudges build up. Kill someone's friend and they might snap and come after the killer, you included.
- Facial expressions that blend between pain, fear, rage, grief, joy, exhaustion and disgust, with tears, sweat and flushed skin.
- Synthesized voices: screams that scale with pain, sobs, gurgles, gasps, death rattles and mumbled speech. All sounds are generated live with the Web Audio API, and the game uses no audio files.

**Tools**
- Guns, melee weapons, explosives, fire and lightning.
- Restraints, surgery and torture tools, 18 drugs (including a permanent Regenerator), and hazards like the guillotine, iron maiden and meat grinder.
- An X-ray view, and a body inspector with a live heart monitor, vitals, a body map, organ health and a full injury report.

![Body inspector](docs/inspector.jpg)

## Controls

| Key | Tool | What it does |
| --- | --- | --- |
| 1 | Drag | Grab and fling bodies. Right-drag works with any tool. |
| 2 | Human | Drop in a new test subject. |
| 3 | Hazards | Traps and devices: spikes, buzzsaw, hydraulic press, bear trap, Tesla coil, laser, acid vat, wrecking ball, water tank, shock chamber, gas chamber, gallows, guillotine, iron maiden, meat grinder, crates and barrels. |
| 4 | Rope | Tie rope between bodies and the walls. |
| G | Restrain | Chair, table, rack, wall shackles, meat hook, stocks, cross, zip ties, hogtie, plastic bag, gag, garrote, and withholding food. |
| H | Surgery | Scalpel, forceps, bone saw, drill, stitches, infection, cattle prod, blowtorch, flaying knife and acid. |
| J | Drugs | 18 drugs, from painkillers to hallucinogens, poisons and the Regenerator. |
| 5 | Revive | Stop bleeding, put out fire and restore blood. |
| K | Inspect | Open a live medical readout for one person. |
| X | Delete | Remove a body, limb or object. |
| 6–0 | Guns | Pistol, rifle, shotgun, sniper and nail gun. |
| Q Y U I O | Melee | Knife, sword, axe, hammer and spear. |
| W E T | Explosives | Grenade, rocket and landmine. |
| F | Flamer | Spray fire. |
| Z | Lightning | Strike with lightning that arcs between people. |

Pressing a tool's key again cycles through its sub-menu. The sub-menu and the toolbar both scroll sideways with the mouse wheel.

| Key | Button | |
| --- | --- | --- |
| S | Slow-mo | Slow motion. |
| Space / P | Pause | Pause the simulation. |
| N | Unseen | People can't see you or your cursor. |
| V | X-ray | See bones and organs; hover a body for its condition. |
| C | Mop | Clean up the blood. |
| R | Reset | Reset the chamber. |
| M | Sound | Sound on or off. |
| Esc | | Close the inspector. |

Hover over any person to see their name, build, blood level, condition, friends and enemies.

![X-ray view](docs/xray.jpg)

## How it's built

- One self-contained `index.html`: plain JavaScript and HTML canvas, with no frameworks, no build step and no dependencies.
- Custom Verlet physics with distance constraints, angular joint limits and capsule collisions.
- All sound effects and voices are synthesized at runtime with the Web Audio API (oscillators, noise and formant filters).
- `thumb.jpg` is a preview thumbnail referenced by the page. `docs/` holds the screenshots used in this README.

## Credits

- UI font: [Chakra Petch](https://fonts.google.com/specimen/Chakra+Petch) by Cadson Demak, licensed under the SIL Open Font License 1.1. It's loaded from Google Fonts, so offline the game falls back to a system font.

## License

[MIT](LICENSE). You're free to use, modify and share it.
