### TLEData
#### Methods of `TLEData` object:
* `TLEData.constructor(tle-line-array)`
  * Creates `TLEData` object with TLE array
  * The constructor takes an array with exactly one (1) TLE, a.k.a 1 satellite
  * A TLE-array exists of 2 or 3 elements, if line `0` is missing, it defaults to `UNKNOWN`
  * Requires a line starting with `1` and a line starting with `2` are obligated
  * The constructor extracts data from the TLE [(What is TLE?)](SGP4#what-is-tle)
  * The constructor does a first set of SGP4 calculations that are the same every time
* `TLEData.sgp4(t)`
  * Returns object like `{pos: a, speed: b}`
  * [What is SGP4?](SGP4#what-is-sgp4)
  * [How do we calculate SGP4?](SGP4#how-do-we-calculate-this-sgp4-thing)
#### Fields of `TLEData` object:
*Extracted Fields from TLE string*

![TLE-example](https://spaceflight.nasa.gov/realdata/sightings/SSapplications/Post/JavaSSOP/SSOP_Help/2line.gif) *Retrieved 6 May 2020*

Variable name | Meaning | Units | Example | type
------------- | ------- | :-----: | -------: | :---:
**Line 0** | *(defaults to UNKNOWN)*
satname | Name of Satellite | - | "NOAA 6" | `string`
**Line 1** |
satnum | Satellite Number | - | 11416 | `int`
classification | Classification (U/C/S) | - | "U" | `string`
epochyear | Epoch Year | YY | 86 | `int`
epochdays | Julian Date Fraction | Days | 50.28438588 | `float`
ndot | Ballistic Coefficient | revs/day² | 0.0000014 | `float`
nddot | Second Derivative of Mean Motion | revs/day³ | 0 | `float`
bstar | Drag Term | radii<sup>-1</sup> | 6.7960 | `float`
elem | Element Set Number | - | 529 | `int`
**Line 2** |
inclo | Inclination | degrees | 98.5105 | `float`
nodeo | Right Ascension of the Ascending Node | degrees | 69.3305 | `float`
ecco | Eccentricity | between 0 and 1 | 0.0012788 | `float`
argpo | Argument of Perigee | degrees | 63.2828 | `float`
mo | Mean Anomaly | degrees | 296.9658 | `float`
no | Mean Motion | orbits/day | 14.24899292 | `float`
revs | Revolution Number | - | 34697 | `int`

*Other (calculated) fields*

Variable name | Meaning | Units | Example | type
------------- | ------- | :-----: | -------: | :---:
jdsatepoch | Days since `01 JAN 4713 BC 12 UTC` | Days | 2458970 | `int`

#### [Read more](SGP4) about SGP4