# Roadmap

What comes next. The feel goes ahead of everything: more wave is only worth making once this one is good to ride.

## 1. The feel first

Nobody has yet said how it feels. It was drawn in software and ridden by bots, and one agent played an early version
from still pictures. So before anything is added, people ride it on real computers and say:

- whether the first ten seconds explain themselves: click, fall, hold `D`, look
- whether the eyes steer the board the way a hand expects, and whether the mouse is too quick or too slow
- whether the speed is felt, and whether the wave is frightening
- whether every fall was their own fault, and whether they knew why
- how the sound is, and whether the picture runs smoothly

And on a real phone, by tilt: whether 19 degrees for a full lean fits a wrist, whether the horizon feels like a window
or makes seasick, whether it is too kind (the bots no longer fall), and whether the picture runs smoothly.

What they say goes ahead of everything below.

## 2. What is thin today

- **There is no second minute.** The course is one minute long, always the same, and a careful rider gets home clean the
  first time.
- **Riding well makes the wave go away.** The game promises a break at your neck, and the bots show the opposite: the
  three calm ones are about 300 to 360 m ahead of it half of the time, where the water gives only a sixth of its push,
  and the one that pumps about 220 m. Only the clumsy one stays near it.
- **The calm line is the fastest.** The bot that keeps to the middle needs 57 s, the one that climbs before the gaps 60
  s, and the one that pumps up and down 63 s. Nothing is gained by daring, so there is nothing to get better at.
- **Your best ride is a mark on a small map**, not somebody on the water beside you.

## 3. What the minutes need

- **The second minute** needs a reason to ride the same wave differently: a choice that is riskier and faster, and that
  a player can see before making it.
- **The tenth minute** needs a skill that keeps growing and something that shows it growing: a line that was impossible
  at first, and a rival who is as good as you were yesterday. New waves come after that, not in its place.

## 4. Three ideas

1. **Stay deep. This is the pick.** The closer to the break, the more the water gives, and clearly more than now, so
   that the fastest line is the frightening one. The roar, the light and the shadow of the lip say how deep you are,
   without a number on the screen. It repairs both thin places at once, needs no new content, and is a change to the
   feel itself. Tilting has a first piece of it: there the break runs harder after whoever gets away (`CHASE` in
   `src/core/lean.ts`), which keeps it at about 140 m. It has worked when a bot that dares beats the bot that keeps to
   the middle by several seconds, falls more often, and the clumsy one still gets home.
2. **Ride beside yourself.** Your best ride as a rider on the water, drawing a line of spray that you can follow or
   beat. The store holds only places along the crest today, so it has to keep the height too.
3. **A wave a day.** The course is already a short list of places. A seed could write a new one each day, the same for
   everyone, with the bots as judges: a wave that they cannot ride is not shown. This is the most work, and it is worth
   it only once one wave is worth ten minutes.

## Open

- **With a mouse one can fall through the sea.** Below the roof of the long rooms, far out past the foot of the wave,
  the rider finds no water, sinks for ever and may even get home down there. Hands that steer at random do it often, the
  bots never. By tilt it is mended (`floatOn` in `src/core/lean.ts`); the same belongs in `stepRider`.
- **WebGPU on iPhones** stays off until it has been seen drawing on a real one. It matters for the page that a phone
  gets and for riding by tilt.
- **A computer with a touch screen and no mouse** gets the phone's page, and so does a tablet. A computer without a
  sensor says so after a tap on the tilt button.
- **`noindex`** stays until the owner says otherwise.
