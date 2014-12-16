The airport JSON file must be in `assets/airports`; the filename should be `ICAO.json` where `ICAO` is the lowercase four-letter ICAO airport code, such as `ksfo` or `kmsp`.

```
{
  "name": "Human-readable name of the airport",
  "level": "easy, medium, or hard; this is a measurement of how 'difficult' it is to manage the volume of aircraft, the wind direction, runways, etc.",
  "radio": "The shortened, human-readable airport name used in radio communications",
  "icao", "The uppercase ICAO airport code",
  "wind": {     // wind is only used for score; aircraft aren't visually affected by it
    "angle": 0, // the heading, in degrees, that the wind is coming from
    "speed": 3  // the speed, in knots, of the wind
  },
  "fixes": {
    "FIXNAME", [0, 0] // the position, in km, of the fix
  },
  "runways": [
    {
      "name":        ["36", "18"],     // the name of each end of the runway
      "name_offset": [[0, 0], [0, 0]], // the offset, in km, of the runway text when drawn on the map
      "position":    [0, 0],           // the position of the center of the runway
      "angle":       0,                // the heading of the first end of the runway ("36" in this case)
      "length":      3,                // the length of the runway, in km
      "delay":       [2, 2],           // the number of seconds it takes to taxi to the end of the runway
      "ils":         [true, false]     // not used yet; indicates whether or not that end of the runway has ILS
    }
  ],
  "departures": {
    "airlines": [
      ["three-letter ICAO airline code", 0], // the number is the weight; if the weight is ["BAW", 1], ["UAL", 0], "BAW" will always get chosen.
      ...
    ],
    "frequency": [3, 4] // the frequency, in minutes, of a new departing aircraft. A random number is chosen between the two.
  },
  "arrivals": [ // note that all arrival positions are fuzzed a little to increase the realism
    { // this is a single arrival direction
      "heading": 180,           // the direction, in degrees, of arriving aircraft when they spawn; these will come from the south
      "airlines": [ ... ],      // see above
      "frequency": [3, 6],      // see above
      "altitude": [3000, 4500]  // the altitude aircraft spawn at
    },
    ...
  ]
}
```