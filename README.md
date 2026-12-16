# IUBAT ICPC Lab Mapping

Live 3D lab finder

A static site that guides contest participants from the main entrance to their lab.

- `index.html`: search by team or university, or pick a building and lab. Plays an animated walk: entrance, dedicated lift, lab.
- `l1.html`, `l5.html`, `l12.html`: interactive three.js models of Level 1 (ground floor), Level 5 (Building 2 / AB 2) and Level 12 (Building 1 / AC 1). Each also works on its own (open the file directly); with `?embed` it takes route commands from `index.html` via `postMessage`.
- `teams.js`: team and university allocation by lab and PC number. IP addresses are intentionally left out of this public copy (the field is an empty string).

Dedicated lifts (edit `LIFT` in `index.html`): Level 5 / Building 2 uses Lift 2, Level 12 / Building 1 uses Lift 3, counted from the left.

Floor plans were modelled from photographed evacuation plans, so door positions are approximate.

Serve the folder with any static server, for example `python3 -m http.server`, and open `index.html`. three.js r128 loads from a CDN.
