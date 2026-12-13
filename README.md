# Bell Flow

A 50-minute kettlebell workout you follow on your phone. Pick a set, pick a focus, and step through each move with a demo video, 2D diagrams from three angles, the reps, and form tips.

Live site: https://parthkasat.github.io/bell-flow/

## What it is

Three full-body sets built for a small room and a few kettlebells. Each set has the same shape:

- **Warm-up:** 6 mobility moves, one pass
- **Blocks A to D:** 3 moves each, 4 rounds, 30 seconds rest between rounds
- **Cool-down:** 6 stretches, one pass

Rotate Set 1, 2, 3 so each one comes back about every 10 days.

The **Full Body Burn** tab is a separate routine, based on [this Instagram post](https://www.instagram.com/p/DfsZoFnxWw2/): 12 moves back to back (rows, cleans, swings, high pulls, American swings, goblet thrusters, push presses, push-ups, then kneeling around-the-worlds, wood chops, curls and tricep extensions), 8 reps each with a 25 lb bell (15 lb for the kneeling moves). Start with 3 rounds and build to 4, resting 60 to 90 seconds between rounds. All moves are done with both hands on one bell. After the rounds comes a one-pass abs finisher: kettlebell leg raises and crunches (10 each), side plank and plank (1 min each), shoulder taps, mountain climbers and side mountain climbers. Warm-up and cool-down are kept short. Focus buttons don't change it. Moves overlap between sets on purpose: you get better at the core lifts while the rest stays fresh.

## How to use it

1. Pick **Set 1, 2, 3** or **Full Body Burn** at the top.
2. Optional: pick a **Focus** (core, shoulders, legs, back, obliques, mobility). You can combine them. The app swaps moves in every block, the warm-up and the cool-down toward that focus and tags them "your focus". **Balanced** goes back to the default.
3. Tap **Next** to move through the workout. Tap any move in the list to jump to it.
4. Each move shows the reps, the weight, how to do it, common mistakes, where you should feel it, a demo video, and Front / Side / Top diagrams.

Your set and focus are remembered on the device.

## Equipment

- Kettlebells: 15, 20 and 25 lb (one of each)
- 5 resistance bands, numbered 1 (lightest) to 5 (heaviest)
- A mat and about a mat's worth of floor space. Marches are done on the spot.

## Safety

- Work at about 7 out of 10 effort and leave 2 to 3 reps in the tank.
- Warm up every time, especially early in the morning.
- Moves that load the neck most: halos, overhead presses, get-ups, windmills. Keep your gaze forward and check with your physio if you have a neck or back issue.
- Stop any move that causes sharp pain, numbness or tingling.

## Notes

- Fat loss around the waist comes mostly from diet. The oblique work builds strength there, but it does not burn fat from that spot.
- The diagrams are hand-built approximations. Use the demo videos for exact form.
- Demo videos belong to their YouTube creators and are embedded from YouTube.

## Editing

Everything lives in `index.html`. The data objects near the top of the script are:

- `SETS`: which moves are in each block of each set
- `REP`, `E`, `TIPS`: reps, weights, cues and form tips
- `VID`: the YouTube video ID for each move
- `TAG`, `POOL`: what each move trains, and which moves the focus buttons can swap in
- `PZ`: the joint angles behind the diagrams

Edit, commit, and GitHub Pages republishes in about a minute.
