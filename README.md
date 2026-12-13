# Mud Delivery

*An offroad driving game about mud, winches and heavy vehicles, built in Unity 6.*

![Driving the jeep down an old forest path on the Veluwe, towards a spring](beelden/veluwe-bospad.jpg)

You deliver cargo and help through forest, meadow and mud, where there are hardly any roads. You choose your vehicle, your route and your gear. The winch is the very last resort.

**Status:** build 43 (December 13, 2026). This is a hobby project of mine, and it is still very early gameplay. The game is playable, but a lot is still rough or missing. Every playtest round produces a new list of improvements; the points from build 43 are being worked on now.

---

## What's in it now

### Mud that gives way
- The ground deforms under the tyres. Turf, sand, clay, gravel, cobblestones and asphalt each behave differently.
- Ruts stay behind, fill up with water and get deeper if you keep spinning.
- Grass can be driven to ruin: first soggy, then mud.
- Wading through water, with breathers, a bow wave and engines that can drown.

![Old cobblestones between a wet meadow and a mud pit on the test grounds](beelden/weide-en-klinkers.jpg)

### Eight vehicles, each with its own role
- **Jeep** (short and long wheelbase), pickup and service truck: scouting and rescue.
- **Light DAF truck** (4x4), also in a long version: the workhorse.
- **6x6 recovery truck:** heavy work and high water.
- **Tractor**, plus a trailer.

Every vehicle has its own drivetrain: clutch, gearbox, transfer case, diff locks and tyres per axle. You can also wreck it: a gearbox that winds up, an engine that overheats, a rollover that leaves damage.

![A jeep on a 36-degree side slope, with the inclinometer at the top right](beelden/jeep-op-zijhelling.jpg)

### Winching and towing
- A winch drum with cable layers, heat and a battery, and a cable that can snap.
- Trees work as winch anchors, but they can snap if you pull too hard.
- Another vehicle can serve as an anchor, or you can tow it.

### A world to drive in
- **Test grounds**, with a section for every ground type.
- **Forest course**, **Mountain track** and **River valley**: a 512 m valley with roads and bridges.
- **The Veluwe**: a generated 2 × 2 km Dutch landscape with heath, drift sand, streams, villages and wind-thrown trees.
- Day and night, rain, fog, sun rays and headlights.
- Sound: wind, birds, rain on the roof, and a diesel sound synthesized for each engine.

![The soggy bank of a spring on the Veluwe, seen from the cab](beelden/veluwe-bron.jpg)

### Playing
- Jobs in an open world: hauling cargo and recovering stranded vehicles.
- You earn euros and buy parts: tyres, lift kits, bumpers, skid plates, a roof rack and an inclinometer.
- A garage and workshop for repairs.
- Cockpit view, with a driver who actually reaches for the controls.
- LAN co-op.
- Mods for vehicles, ground types and objects.
- Dutch and English.

![The shop and the jeep's dashboard](beelden/winkel-en-dashboard.jpg)

---

## How it's made

The game is built by a team of AI agents ([Claude Code](https://claude.com/claude-code)), each with its own specialty:
- driving physics and mud;
- levels;
- light and sky;
- 3D models;
- the shop;
- menus;
- engine sound.

A manager agent hands out the work and checks every change before it goes into the game. Fixed tests are part of that check: with a feature switched off, everything must stay bit-for-bit identical to what was there before. New things first appear only on the test grounds.

The source code is private. This page shows how the game is coming along.
