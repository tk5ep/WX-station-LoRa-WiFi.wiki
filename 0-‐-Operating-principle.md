The operating principle is described here.<br />

The main loop works at a 1s rate.<br />
There are several counters that are counting 10 s, 1 min, 2 mins, 10 mins, 1 hour and 1 day.<br />

**Permanently**<br />
The rain tiping sensor does fire an interrupt and the raincounter is increasead.<br />

**Each second :** <br />
The wind sensors are measured and the wind calculations are done. (wind speed and direction, gust speed and direction)<br />
The display is refreshed the show the time remaining before next transmission.<br />

**Each 10 second**<br />
The uptime is calculated.<br />

**Each min**<br />
The rain values are calculated.<br />

**Each 2 min**<br />
The sliding wind value over the last 2 min are calculated.<br />

**Each hour**<br />
The last hour rain value is resetted.<br />

**Each day**<br />
The daily rain value is resetted.<br />