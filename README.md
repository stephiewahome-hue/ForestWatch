# ForestWatch 🌲

A beginner geospatial ML project: teach a computer to look at a satellite
picture and color in "this part is forest" vs "this part is not forest."
This is called **semantic segmentation**.

## What's in this project

```
ForestWatch/
├── data/
│   ├── images/     <- the satellite pictures (input)
│   └── masks/       <- the black & white "answer keys" (white = forest)
├── scripts/
│   └── check_data.py   <- sanity-check that images and masks line up
├── data_check.png       <- a preview image made by check_data.py
└── README.md
```

## Where the data came from

Pulled from MinerAI (minerai.space), using their **ArcGIS satellite imagery**
provider (real aerial/satellite photos, not a drawn map). Covers a mix of:
- Forest: part of the Amazon rainforest, Karura Forest (Kenya)
- Non-forest: Sahara desert, Chalbi desert, and a general saved map area

16 image+mask pairs total. This is a **small prototype dataset** - good for
learning the full pipeline (load data -> train -> test), but too small to
expect a highly accurate model. More data = better results, later.

## How to use this (step by step)

1. Open this folder in VS Code.
2. Make sure Python is installed, then install what we need:
   ```
   pip install matplotlib pillow torch torchvision --break-system-packages
   ```
3. Run the sanity check:
   ```
   python scripts/check_data.py
   ```
   This opens/saves `data_check.png` - look at it and confirm the white
   blob in each mask actually sits on top of the forest in the real photo.

## What's next (not built yet)
- A training script that teaches a small model (e.g. U-Net) to predict
  masks from images
- An evaluation step to see how accurate it is
- More data, since 16 pairs is a tiny practice set

## Results (first training run)

Trained a small U-Net on 13 images, validated on 3 held-out images, 30 epochs.

| Metric | Score | What it means |
|---|---|---|
| Pixel accuracy | 63.6% | A coin flip gets ~50%, so the model learned *something*, but not much |
| IoU (forest overlap) | 44.7% | A solid model usually scores 80%+ here |

## Known limitations (write these up honestly in any report)

1. **Dataset is far too small.** 13 training images is not enough for a
   segmentation model to learn a generalizable concept of "forest" - it
   is mostly memorizing quirks of those specific photos rather than
   learning transferable patterns. This is the single biggest driver of
   the weak scores above, not a flaw in the model architecture or code.
2. **Limited diversity of non-forest examples.** Current non-forest data
   is desert + one mixed area only. A model meant for real-world use
   would also need urban, water, farmland, grassland, and snow examples,
   or it risks learning shortcuts specific to desert-vs-forest contrast
   rather than a true forest/non-forest boundary.
3. **Possible label inconsistency spotted in chalbi_desert data** - two
   of the four chalbi_desert masks show 56% and 98% "forest" pixels,
   which is unexpected for desert imagery and should be manually
   reviewed on the labeling platform before being trusted in a future
   training run.
4. **Training/validation split is tiny (13/3).** Validation loss is noisy
   epoch to epoch (visible in the training log) - with only 3 validation
   images, a single hard or mislabeled example can swing the score a lot.
   This score should be read as a rough signal, not a precise benchmark.

## Suggested next steps (for a v2 of this project)
- Pull substantially more image/mask pairs per class from MinerAI
  (aim for dozens to hundreds, not tens)
- Manually re-check chalbi_desert masks for the mismatch noted above
- Add non-forest examples beyond desert (urban, farmland, water, snow)
- Once data is larger, re-run `scripts/train.py` and compare metrics
  against this baseline (63.6% accuracy / 44.7% IoU) to measure real
  improvement
