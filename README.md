# Mud Delivery

*An offroad driving game about mud, winches and heavy vehicles, built in Unity 6.*

![Driving the jeep down an old forest path on the Veluwe, towards a spring](beelden/veluwe-bospad.jpg)

You deliver cargo and help through forest, meadow and mud, where there are hardly any roads. You choose your vehicle, your route and your gear. The winch is the very last resort.

**Status:** December 17, 2026 (latest playtest build: 52). This is a hobby project of mine, and it is still very early gameplay. The game is playable, but a lot is still rough or missing. Every playtest round produces a new list of improvements, and those are being worked through one by one.

**Be warned: right now it is fairly hardcore.** This is not an arcade game. You have to think like a real offroad driver: when to engage 4x4, when to drop into low range, when to lock the diffs, how much weight you put on your tyres and how much throttle the ground can take. Get it wrong and you dig yourself in, or you break something.

---

## Driving takes thought

### You run the drivetrain yourself
- **Clutch on the mouse.** Hold the button to push the pedal in, move the mouse to let it come up. Let it bite slowly and the jeep creeps; dump it in second against the brake and the diesel stalls.
- **Gearbox, transfer case and locks.** A manual or automatic gearbox, high and low range, 4x4 on or off, and diff locks per axle.
- **The engine has a real torque curve** and a turbo that needs time to spool. Floor it without boost and you get black smoke, not power.

### Use it wrong and it breaks
- Forcing the transfer case into low while it is not ready makes it grind, and it wears for as long as you hold it.
- Engaging 4x4 while the wheels turn at different speeds gives a bang through the driveline.
- Driving around on hard ground with 4x4 or the diff locks engaged winds the driveline up: axles and tyres wear.
- Diff locks only go in below 8 km/h with the wheels turning together. Full throttle with the locks in, against a log, and a driveshaft snaps.
- Shifting down too early on a descent over-revs the engine and makes the tyres slide.
- Slip the clutch for half a minute and it fades; keep going and it burns.
- A worn transfer case can jump out of low range or 4x4 by itself.
- Water above the air intake drowns the engine. A tree at 30 km/h pushes the radiator into it; a hard hit bends the chassis, and the car pulls to one side.

![A jeep sinking into soft sand, with the ground piling up around the wheels](beelden/jeep-zakt-in-zand.jpg)

### Weight, tyres and ground
- The ground uses real soil-mechanics values (sand, clay, turf, gravel). How deep a tyre sinks depends on how much weight it carries and how wide it is: a loaded 6x6 sinks deeper than an empty jeep.
- Tyre pressure matters. Aired-down tyres spread the weight and float on sand; hard tyres roll easier on the road.
- In sand, grip only comes when the wheels slip a little. Too much throttle and you dig in; easing off gets you out.
- Mud is wetter after rain, and carrying cargo changes everything: ratchet straps, payload, springs that sag.

![The jeep stuck deep in a mud pit, leaning to one side, with its reflection in the water](beelden/jeep-vast-in-modder.jpg)

![The jeep in tall, wet grass on the test grounds](beelden/jeep-in-hoog-gras.jpg)

### Suspension you can see working
- The axles articulate over rocks and bumps, the springs compress, and on crossed bumps a wheel lifts clear off the ground.
- Every wheel carries its own load, so where the weight goes decides which wheel still has grip.

![Crossed bumps: the front wheel hangs in the air while the other one is pushed up](beelden/vering-kruisbulten.jpg)

![Crawling over the rocks, one front wheel pushed high up](beelden/vering-keien.jpg)

### From the driver's seat
- **A working dashboard.** Speedometer and rev counter, gauges for fuel, engine temperature, battery voltage, tyre pressure and clutch temperature, warning lights, and switches with clear icons for 4x4, low range, the diff locks, the sway bar and the winch.
- **Use the controls in the cab.** Hold Ctrl and click a switch, the gear lever, the handbrake or the roof lamp. The driver reaches for it too.
- **Made to look used:** grained plastic, a leather steering wheel with brushed spokes. The long jeep and the pickup share the same cab.
- **At night** the dials glow, and a dome light (on the test grounds for now) lights up the cab.

![The jeep's dashboard from the driver's seat: leather steering wheel, speedometer, rev counter and gauges](beelden/cabine-dashboard.jpg)

![From the passenger seat: the driver, the switch panels with their icons, and the gear and transfer levers](beelden/cabine-bijrijder.jpg)

![At night the dials glow behind the steering wheel](beelden/cabine-nacht-meters.jpg)

![The jeep at night with the dome light on](beelden/cabine-binnenlampje.jpg)

---

## What's in it now

### Mud that gives way
- The ground deforms under every tyre and stays deformed. It is pushed aside into walls, thrown back behind a spinning wheel, and the deepest mud slowly creeps back.
- Turf, sand, clay, gravel, cobblestones and asphalt each behave differently.
- Ruts stay behind, fill up with water and get deeper if you keep spinning.
- Grass can be driven to ruin: first soggy, then mud.
- Wading through water, with breathers, a bow wave and engines that can drown.

![Seen from above: the jeep in dark mud, throwing clods, with deep ruts behind it](beelden/sporen-van-boven.jpg)

![From behind: the jeep in the mud pit, with clods and ruts in front of the camera](beelden/modder-sporen-achter.jpg)

![The jeep on an old cobblestone path between wet meadows on the test grounds](beelden/weide-en-klinkers.jpg)

### Eight vehicles, each with its own role
- **Jeep** (short and long wheelbase), pickup and service truck: scouting and rescue.
- **Light DAF truck** (4x4), also in a long version: the workhorse.
- **6x6 recovery truck:** heavy work and high water.
- **Tractor**, plus a trailer.

Every vehicle has its own drivetrain, weight and tyres per axle, so each one has to be driven differently.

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

### Native mod support
Modding is built into the game itself, not bolted on afterwards. You don't need Unity:
- **Drop a folder in `Mods`** next to the game. Each mod is a `mod.json` plus plain JSON files.
- **Add or change vehicles:** start from an existing one with `basedOn` and only change what you want, such as engine, gearbox, axles, tyres, winch, brakes, steering, weight and garage bay. A modded vehicle shows up in the garage like any other.
- **Add your own 3D models** as `.glb` files (from Blender or any other 3D tool). The game finds the parts by their names, such as the wheels, the skid plates and the roof rack.
- **Also moddable:** ground types, objects in the world, trailers, shop parts and engine sounds.
- **Friendly JSON:** comments allowed, words instead of numbers for choices, and error messages with the line number and a suggestion. Every load writes a report.
- **Mods on or off** from the main menu.
- **In LAN co-op,** the host's mods are sent to the other players automatically (data only).

### Playing
- Jobs in an open world: hauling cargo and recovering stranded vehicles.
- You earn euros and buy parts: tyres, lift kits, bumpers, skid plates, a roof rack and an inclinometer.
- A garage and workshop for repairs.
- Cockpit view, with a driver who actually reaches for the controls.
- LAN co-op.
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
