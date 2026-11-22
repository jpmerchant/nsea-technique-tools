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

The data comes from SWUM runs of one generic swimmer (1.71 m, 65 kg). It is illustrative, not a
prediction for any swimmer. The scripts that produce it, the method and the results live in JP's
NSEA Swim folder (`90 Tools & Apps/SWUM/claude-engine/freestyle-error-dials/`).

## Embedding

    <iframe src="https://jpmerchant.github.io/nsea-technique-tools/freestyle-dials/"
            style="width:100%;height:1900px;border:0" loading="lazy"
            title="Freestyle: degrees away from good"></iframe>

Link straight to one error or pair with a hash, e.g. `#short-push` or `#dropped-elbow--kick`.
