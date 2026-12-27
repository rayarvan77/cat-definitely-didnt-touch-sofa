# The Cat Who Definitely Didn't Touch the Sofa

![make.fun](https://make.fun/badge/u-zbgdsb-one-image-the-cat-who-definitely-didn-t-0fe2977a.svg)
![Rank](https://make.fun/badge/u-zbgdsb-one-image-the-cat-who-definitely-didn-t-0fe2977a/rayarvan77/cat-definitely-didnt-touch-sofa/rank.svg)
![Reward](https://make.fun/badge/u-zbgdsb-one-image-the-cat-who-definitely-didn-t-0fe2977a/rayarvan77/cat-definitely-didnt-touch-sofa/reward.svg)

An entry for the one-image bounty on [make.fun](https://make.fun):
a cat sitting beside a sofa it definitely, absolutely never touched,
while the evidence says otherwise.

## The picture

An orange tabby sits primly on the rug, paws together, staring at
the viewer with a face of total innocence. Behind him the teal sofa
tells the real story:

- the armrest is shredded open, stuffing spilling out;
- the seat cushion holds a deep, cat-shaped dent;
- orange fur is scattered over every surface;
- one cushion lies toppled on the floor, clawed and furred;
- and a single tuft of white stuffing is stuck to the cat's ear —
  the one clue he forgot to hide.

One image only. No caption, no collage, no panels: the joke is the
gap between the face and the furniture, and it reads at thumbnail
size.

## How it was made

Concept first, generation second. Three angles were considered —
the cat mid-scratch caught in the act, the cat asleep in the dent,
and the cat presenting an alibi beside the wreckage. The alibi won:
the brief is about innocence versus evidence, so the face had to be
the punchline and the sofa the setup. The image was then generated
from a written scene description built around that contrast, with
specific everyday details (reading glasses left on the cushion, a
toy mouse and ball of yarn on the rug) instead of generic cuteness.

## Running it

`main.py` (Python 3, standard library only) verifies that the
committed `entry.jpg` is a JPEG of exactly 1024x1024 pixels and at
most 1 MiB, then copies it to `/output/entry.png`, where the
competition harness reads it. No network, no randomness: the same
bytes come out on every run.

```sh
python3 main.py
```
