Main:
* Creating a main menu (Kai)
* Endless world generation with seed (Kai)
  * Making the world harder over time (by assigning difficulty to segments, new segments get harder)
* Dying for negative obstacles (Evil PowerCharge, WallSegment (when too slow), Laser) (both)
  * Triggered by Matthis
  * What happens implemented by Kai
* Getting a highscore at the end (Kai)
  * View for adding bonus points etc., eventually get to the leader board
* Saving highscore locally in a leaderboard (for now) (Kai)
* Combos give bonus points 
  * Triggered when doing something perfectly or good in a certain time frame (Matthis)
  * The actual bonus points and calculation (Kai)
* More points with higher speed (or as a speed modifier)(Kai)
* Obstacles (Matthis)
  * Laser that shoots at a whole lane after some initial feedback / delay
  * Evil power charger (kills when not timed good, perfectly or at all)
  * Positive point pickups (just collect them to gain points, no speed up)
* Faster speed on transition to keep z-speed (Matthis)
* Sound effects: (Matthis)
  * When triggering things correctly (PowerCharge, Evil PowerCharge, PowerLane, Slow down)
  * When triggering things not correctly (or at all), (same as above)
* Making segments with a certain length for beat (Matthis)
  * Making segments with length multiples of 4 (4, 8 and 12) units with 5 points (start and end belong to the previous/ next segment)
  * Placing obstacles, lane switches,  etc. on odd beats (1,3,5,7, ...)
* Feedback: (Kai)
  * When to trigger things, when not
  * Making obstacles more obvious / visible
  * Visualize obstacles (Evil power charge)
  * Improve visibility of transitions (seem small because of motion blur)

Secondary:
* Tutorial level (hand placed, show each obstacle once)
* Mini-bonuses at the end (e.g. mini-achievements like getting 3 perfects in a row)
* Daily and weekly dungeons (with fixed seed, getting seed online)
* Online leaderboard (sort by daily, weekly and global (show seed at global))
* Feedback for WallSegment (the side where you can stick yourself to), that you can stick and unstick to it at all times (e.g. fill empty space with polygon that interpolates the colors)
* Options, e.g. remappable keys