# Gas Law Lab
An offline, open-source ideal gas law calculator for students.

## Getting started
Download this repository (Code → Download ZIP), extract it, and open index.html in a modern browser. No installation, build step, server, or network connection is needed after download.

## How to use
Select the quantity to solve for: pressure, volume, amount, or temperature. Enter positive numbers for the other three quantities and click Calculate. The result shows the rearranged equation and is rounded to six significant digits.

Units are fixed: pressure in atmospheres (atm), volume in litres (L), amount in moles (mol), and temperature in kelvin (K). Convert Celsius first: K = °C + 273.15. The gas constant is R = 0.082057366 L·atm/(mol·K).

## Example and checks
For V = 22.414 L, n = 1 mol and T = 273.15 K, solving for P should give approximately 1 atm. For P = 1 atm, n = 1 mol and T = 273.15 K, solving for V should give approximately 22.414 L.
To check validation, try an empty, zero, or negative known value: the calculator should show an error rather than a result. Switch the unknown to check all four rearrangements.

## Scope
This is an educational ideal-gas approximation, not a real-gas model. Deviations can be significant at high pressures or low temperatures. It is not intended for safety-critical or engineering decisions.
The page performs calculations locally in the browser; it has no external dependencies or analytics.

## Contributing
Issues and pull requests for corrections, accessibility, tests, or clearer explanations are welcome. Include steps to reproduce bugs and expected versus actual results.

## License
MIT; see [LICENSE](LICENSE).
