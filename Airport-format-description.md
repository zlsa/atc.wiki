The airport JSON file must be in `assets/airports`; the filename should be `ICAO.json` where `ICAO` is the lowercase four-letter ICAO airport code, such as `ksfo` or `kmsp`.

```
{
  "name": "Human-readable name of the airport",
  "level": "easy, medium, or hard",
  "radio": "The name, used in radio communications",
  "icao", "The uppercase ICAO airport code",
  "position", ["lat", "lon"] // the latitude/longitude of the "center" of the airport; see comments below
  "wind": {     // wind is only used for score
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
      "position":    ["lat", "lon"],   // the position of the center of the runway
      "end":         [                 // the ends of the runway
                       ["lat", "lon"],
                       ["lat", "lon"]
                     ],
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
      "radial": 180,            // the direction, in degrees, of arriving aircraft when they spawn; these will come from the south
      "heading": 0,             // the direction airplanes will be pointing when they spawn; will be opposite of "radial" if omitted
      "airlines": [ ... ],      // see above
      "frequency": [3, 6],      // see above
      "altitude": [3000, 4500]  // the altitude aircraft spawn at
    },
    ...
  ]
}
```

For `lat, lon` fields, you can either use the standard `[x, y]` notation or the new `["LAT", "LON"]` notation. The latter uses this format:

    ["N or S followed by a latitude", "W or E followed by a longitude", "optional altitude ending in 'ft' or 'm'"]
where latitude and longitude are numbers that follow this format:
    <degrees>[d|°][<minutes>m[<seconds>s]]

If you use a `["lat", "lon"]` combination for any `position`, you _must_ set the `position` of the airport as well; if you use `end`, `length` and `angle` are not needed (but can be used to override `end`).