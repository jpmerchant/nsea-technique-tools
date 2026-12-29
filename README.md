# NSEA technique tools

Interactive technique demos for NSEA Swim (Northside Elite Aquatics), built on
[SWUM](https://www.swum.org/), the swimming human simulation model from the Nakashima lab.
Served with GitHub Pages and embedded on nseaswimteam.com.

## Tools

- `freestyle-dials/`: **Freestyle: degrees away from good.** Seven freestyle errors (dropped
  elbow, broken wrist, crossover entry, short push, long glide, weak kick, head lift), each at six
  levels from good technique, alone or any two combined. Animated model swimmer with a ghost of good
  technique; speed, effort, efficiency, arm gap (IdC), body angle and an eo-style hand-force split.
  - `index.html`: the page (self-contained; loads the JSON beside it)
  - `tool_data.json`: good technique and every single-error level
  - `pairs/<a>__<b>.json`: each pair of errors at every combination of levels, loaded on demand
- `butterfly-dials/`: **Butterfly: degrees away from good.** Eight butterfly errors (wide pull,
  pressing down, short push, hand pause, weak second kick, mistimed kick, too much up and down, high
  breath), alone or any two combined. The headline number is speed for the same effort. Same file
  layout as the freestyle tool.

- `backstroke-dials/`: **Backstroke: degrees away from good.** Eight backstroke errors (surface
  entry, crossover entry, straight-arm pull, wide push, arm pause, flat body, head up with hips low,
  knee kick), alone or any two combined. Same headline number and file layout as the butterfly tool.

- `breaststroke-dials/`: **Breaststroke: degrees away from good.** Eight breaststroke errors (wide
  pull, pulling too far back, high breath, knees under hips, wide knees, toes pointed, early kick,
  long glide), alone or any two combined. Adds a speed-through-one-stroke chart. Same headline number
  and file layout as the butterfly tool.

The data comes from SWUM runs of one generic swimmer (1.71 m, 65 kg). It is illustrative, not a
prediction for any swimmer. The scripts that produce it, the method and the results live in JP's
NSEA Swim folder (`90 Tools & Apps/SWUM/claude-engine/`, one folder per tool).

## Embedding

    <iframe src="https://jpmerchant.github.io/nsea-technique-tools/freestyle-dials/"
            style="width:100%;height:1900px;border:0" loading="lazy"
            title="Freestyle: degrees away from good"></iframe>

Link straight to one error or pair with a hash, e.g. `#short-push` or `#dropped-elbow--kick`.
The butterfly, backstroke and breaststroke pages embed the same way from
`.../nsea-technique-tools/butterfly-dials/`, `.../backstroke-dials/` and `.../breaststroke-dials/`.
