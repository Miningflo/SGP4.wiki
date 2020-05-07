### Static fields:
*Symbol clarification, see [notes](#notes)*

Variable name | Value | Description
------------- | ----- | ---
ke | sqrt(g * m) | -
k2 | 5.413080 × 10<sup>-4</sup> | ½ × J<sub>2</sub> × α<sub>E</sub><sup>2</sup>
s | 1.01222928 | SGP4 constant
xkmper | 6378.135 | Radius of the earth
ae | 1 | Radius of the earth / radius
qoms2t | 1.88027916 × 10<sup>-9</sup> | (q<sub>0</sub> - s)<sup>4</sup>
j3 | -.253881 × 10<sup>-5</sup> | The third gravitational zonal harmonic of the Earth
a30 | -j3 * ae<sup>3</sup> | -
k4 | 0.62098875 × 10<sup>-6</sup> | -
### Static methods:
* `Constants.epochdate(year, days)`
  * Convert a year (YY) and a day (since `01 JAN`) to a `Date`-object
* `Constants.torad(x)`
  * Convert an angle in degrees to radians
* `Constants.todeg(x)`
  * Convert an angle in radians to degrees
* `Constants.getSolarPosition(date)`
  * Get the longitude and latitude of the sun on a given `Date()`
* ~~`Constants.getLonLat(coords)`~~
  * Convert SGP4 coordinates in array `[lon, lat]`
* ~~`Constants.isLit(coords, date)`~~
  * Check if a certain position is lit by the sun at a given time `true | false`
* `Constants.parse(xxxx±n)`
  * Parse the `xxxx±n`-format given in TLE to `xxxx`<sup>`±n`</sup>
### Notes:
Symbol | Description
:---: | ---
J<sub>2</sub> | The second gravitational zonal harmonic of the Earth
J<sub>3</sub> | The third gravitational zonal harmonic of the Earth
α<sub>E</sub> | The equatorial radius of the Earth