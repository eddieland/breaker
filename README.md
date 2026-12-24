# Breaker

A browser game for a computer: ride the face of a wave taller than a church and stay ahead of the break.

The wave breaks along its crest, toward you. Hold `D` to press into the wall and turn your eyes to steer: look into the
wall and you climb, look away and you drop. Height is speed, the water is quickest just ahead of the break, and between
the peaks you fly.

It began as a prototype in [eddieland/cutaway](https://github.com/eddieland/cutaway/pull/65), which also gave it the
renderer setup, the resolution governor, the seeded random numbers and two small page helpers.

## Run it

```sh
npm install
npm run dev
```

Open the address it prints on a computer and click. Then:

- **Mouse** to look, **D** into the wall, **A** away from it. The arrow keys work too, and W and S push a little.
- **R** starts over, **Esc** pauses.
- A fall puts you back in the air a little earlier on the wave within half a second, and the clock keeps running.

A phone gets the same wave riding itself, says what the game needs, and has a button that sends the link on.

| In the address | Does                                                                                      |
| -------------- | ----------------------------------------------------------------------------------------- |
| `?gl=1`        | WebGL 2, which iPhones get anyway                                                         |
| `?webgpu=1`    | WebGPU on an iPhone too                                                                   |
| `?light=1`     | Fewer points in the sea and less spray, for a slow machine                                |
| `?phone`       | The page that a phone gets                                                                |
| `?step=1`      | Time stands still until `breaker.advance(ms)` is called: for a script that plays          |
| `?offscreen=1` | Draws without showing it: how to check WebGPU on a machine with no GPU (`gfx.readPixels`) |

## What is in it

- **One wave, as a formula.** Three numbers a slice (how high, how far it turns over, where its foot is) make the whole
  sea. The rider and the picture read the same table of curves (`src/core/wave.ts`), so the water you see is the water
  you ride.
- **One course** of 3,850 m: a drop, a short room under the lip, a leap, a room, two leaps, and the long room out.
- **Your best ride** goes along as a mark on the small map, and the clock says how far behind it you are. It stays in
  the browser, and nothing is sent anywhere.
- **All of it is made in code**, picture and sound: there are no model, texture or audio files.

`src/core` is the riding: wave, rider and a steady rider, without a screen. `src/app` is the page around it, three.js
with TSL. `tools` holds the bots, their tests and the browser check.

## Measured

By bots, not by people: `npm run bot -- crowd`, 24 slightly different riders of each kind.

|                                         | get home | without a fall | falls a ride | time        |
| --------------------------------------- | -------- | -------------- | ------------ | ----------- |
| does nothing                            | 0        |                |              |             |
| holds the key, never looks              | 1        | 0              | 1.0          | 76 s        |
| holds the key, looks where it goes      | 24       | 23             | 0.0          | 67 to 81 s  |
| keeps to the middle                     | 24       | 24             | 0.0          | 59 to 71 s  |
| climbs before the gaps                  | 24       | 23             | 0.0          | 60 to 83 s  |
| pumps up and down                       | 24       | 24             | 0.0          | 62 to 72 s  |
| clumsy: late eyes, lets go now and then | 24       | 5              | 2.0          | 72 to 197 s |

## Not checked

The frame rate on a real graphics card, how it sounds, and how the mouse feels in a hand: everything here was drawn in
software, and bots have no hands.

MIT, see [LICENSE](LICENSE).
