Main:
* Creating a main menu
* Endless world generation with seed
  * Making the world harder over time (by assigning difficulty to segments, new segments get harder)
* Dying for negative obstacles (Evil PowerCharge, WallSegment (when too slow), Laser)
* Getting a highscore at the end
* Saving highscore locally in a leaderboard (for now)
* Combos give bonus points (triggered when doing something perfectly or good in a certain time frame)
* More points with higher speed (or as a speed modifier)
* Obstacles:
  * Laser that shoots at a whole lane after some initial feedback / delay
  * Evil power charger (kills when not timed good, perfectly or at all)
  * Positive point pickups (just collect them to gain points, no speed up)
* Sound effects:
  * When triggering things correctly (PowerCharge, Evil PowerCharge, PowerLane, Slow down)
  * When triggering things not correctly (or at all), (same as above)
* **Making segments with a certain length for beat (TODO: what length?)**
  * **Placing obstacles according to beat**
* Feedback:
  * When to trigger things, when not

Secondary:
* Tutorial level (hand placed, show each obstacle once)
* Mini-bonuses at the end (e.g. mini-achievements like getting 3 perfects in a row)
* Daily and weekly dungeons (with fixed seed, getting seed online)
* Online leaderboard (sort by daily, weekly and global (show seed at global))
* Feedback for WallSegment (the side where you can stick yourself to), that you can stick and unstick to it at all times (e.g. fill empty space with polygon that interpolates the colors)
* Options, e.g. remappable keys