# Changes

## Not released yet

- For Macs: all that is new since 0.2.0-beta.1, and cooler at high speed and on rough roads.

## 0.3.2

For Windows. The Mac's package is still 0.2.0-beta.1.

- "Racetrack kerbs" in Road: the FIA's five types (Vallelunga, Melbourne, bevelled, combination, double negative), and one of your own to set. How far the tyre is on it and its grip can be set, and "Comes and goes" lets it run onto one kerb after another. Also `torus_tyre_run --kerb fia1-50`; `--help` lists them all.

## 0.3.1-beta.2

For Windows. The Mac's package is still 0.2.0-beta.1.

- In Chinese and Japanese, the tyre's data, the fit's targets and the fitted parameters have names in that language. Hold the mouse over an item of the data or a target for its name in the file; the search in "Tyre Data" finds both. The files, the command line and the CSV keep their names.
- The 3D view's colour scale, and the forces in "Now", are in that language too.

## 0.3.1-beta.1

For Windows. The Mac's package is still 0.2.0-beta.1.

- The 3D view draws a lit, solid tyre on a wheel and a road. "Solid" off: the model's parts, as before.
- The 3D view is drawn by the graphics card, with smooth edges. On Windows with Direct3D 12 or Vulkan.
- "Graphics" in Settings: Direct3D 12 or Vulkan, the 3D view on or off the graphics card, and its anti-aliasing.
- "Draw distance" in Settings: how far the 3D view's road goes, 1 to 10 m.
- Full screen: F11 for the window (Windows), and "Full screen" in the 3D view for the tyre alone. Esc comes back.
- What is on the road is drawn as it is: steel bars, stones, potholes, cracks and tarred seams, on asphalt, soil or gravel.
- "Stay above the road", on to begin with: the 3D view's camera does not go under the road, but for the view "Below".
- "Suspension": the wheel on a spring and a damper under a quarter of a car. It hops, leaves the road and lands. The 3D view shows the strut, the arm and the brake move with it. "Fore-and-aft give" lets it swing on its bushes along the road too. Also `torus_tyre_run --suspension` and `--fore-aft`.
- "Native precision, not in real time": every step of the tyre short and worked out whole, 6 to 11 times the work. It matters at 200 km/h and more. Also `torus_tyre_run --precise`.
- "Curvature": the tyre rolling round a bend (turn slip). Also `torus_tyre_run --curvature`, whose tables have a new column, `curvature_1_m`.
- "Pin as reference" keeps the force curves beside the next ones. Curves of other conditions are drawn faint and say what they are of.
- Up to four more threads take a part of the work where one cannot keep real time, and "Now" says so where it still does not.
- "Settings": English, Chinese or Japanese, the units, and a limit on pictures a second.
- Softer colours for temperatures, on the tyre and on the tread maps, and pictures drawn in less time.
- Slow motion is smooth on Windows.

## 0.2.0-beta.1

The first test version, for Windows and for Macs with Apple silicon.

- The window: the tyre in 3D, its contact, temperatures and wear, force curves and data.
- `torus_tyre_run`: rolls a tyre from a command line and writes CSV.
- `tyre_mcp.py`: an MCP server that gives the same to an AI.
