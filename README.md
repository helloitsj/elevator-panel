# Elevator Panel

A pretend-play elevator control panel for iPad. It is one static page with no backend and no data storage, hosted on GitHub Pages.

## Set up on the iPad
1. Open the GitHub Pages link in **Safari**.
2. Tap **Share → Add to Home Screen**. It then opens full screen and works offline.
3. Optional kid lock: **Settings → Accessibility → Guided Access**. Turn it on, open the app, and triple-click the top or side button to lock the iPad into the app.
4. The first tap turns on sound and voice (an iOS requirement). Check that the ringer/silent switch and the volume are up.

## How it plays
- **Floor buttons**: queue several floors. The car stops at each one in travel order, like a real elevator.
- Screen: building display on the left (floor number, direction arrow, speed, height, doors, and a skyscraper with a pink marker that tracks the car; white ticks mark selected floors). Floor keys are touch keys on the right; only Open/Close/Alarm/Phone/Stop are mechanical.
- Top bar: date and time.
- **White border** = selected floor. **Blue border** = the floor the car is on or passing.
- **Open / Close**: hold the doors open or close them early.
- **Alarm**: rings a bell. **Phone**: rings, then a helper voice answers. **Stop**: emergency stop; press again to resume.
- **Grown-up mute**: press and hold the top date/time bar for 2 seconds. "MUTED" shows on the screen.

## Change the floors
Edit `CONFIG.floors` near the top of the `<script>` in `index.html`. List floors bottom to top:
```js

```
The lobby (`lobby: 'L'`) gets the full-width button. All other floors fill the grid (`columns: 4`), with the highest row at the top. To change spoken names, edit `CONFIG.spoken`. Ride feel: `maxV` and `accel` (floors/s), `doorMs`, `holdMs`. The SPEED readout is scaled by `speedScale` (cosmetic); HEIGHT uses `metersPerFloor`.

After changing files, bump `CACHE` in `sw.js` (e.g. `elevator-v2`) so installed iPads pick up the update.
