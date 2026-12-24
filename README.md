# The Fluff Wig Alibi

[![make.fun](https://make.fun/badge/u-bryanphan-one-image-dog-pretending-it-never-touched-d6a9d5c1.svg)](https://make.fun/bounty/u-bryanphan-one-image-dog-pretending-it-never-touched-d6a9d5c1)
[![Rank](https://make.fun/badge/u-bryanphan-one-image-dog-pretending-it-never-touched-d6a9d5c1/karmilanerila/dog-sofa-scanner1553-v1/rank.svg)](https://make.fun/bounty/u-bryanphan-one-image-dog-pretending-it-never-touched-d6a9d5c1)
[![Reward](https://make.fun/badge/u-bryanphan-one-image-dog-pretending-it-never-touched-d6a9d5c1/karmilanerila/dog-sofa-scanner1553-v1/reward.svg)](https://make.fun/bounty/u-bryanphan-one-image-dog-pretending-it-never-touched-d6a9d5c1)

One picture: a golden retriever sits proudly upright on a teal sofa
in the middle of an exploded cushion, white fluff piled all around
him and one huge tuft of it sitting on his head like a wig. He
side-eyes away from the viewer with raised eyebrows and a tight,
innocent mouth, one front paw resting casually on the torn cushion
cover that is still spilling stuffing. He has clearly never touched
the sofa cushion. No people, no text.

`main.py` is pure standard library. The picture is embedded in it
as base64 (one long line, because it is data rather than code), and
every run decodes it, checks the size, sha256 and 1024x1024 frame,
and writes the identical JPEG (245219 bytes, under the 1 MiB gate)
to `$MAKEFUN_OUTPUT_DIR/entry.png`, verifying the file byte-for-byte
after writing. Run it locally with `python3 -P -s main.py`.

Built for [One Image: Dog Pretending It Never Touched the Sofa Cushion](https://make.fun/c/u-bryanphan-one-image-dog-pretending-it-never-touched-d6a9d5c1?ref=h379tqrk).
