AUGMENT HUNT - A Data Augmentation Game
=======================================

Concept demonstrated: Data augmentation (geometric and photometric image
transformations) and the invariance it teaches a vision model.

HOW TO RUN
----------
Double-click augment-hunt.html. It opens in any modern browser
(Chrome, Edge, Firefox). No installation or internet connection needed.

WHAT'S INSIDE
-------------
1. Play
   - A mosaic of object tiles is shown, along with one "augmented target".
   - Find the original tile the target was made from before time runs out.
   - Bonus quiz: name which augmentations were applied (+50 each correct,
     -25 each wrong pick).
   - The answer screen shows the exact parameters, the combined 2x3 affine
     matrix, and why each augmentation is used when training models.
   - Difficulty grows with each level: larger grid (3x3 to 6x6), up to
     3 stacked augmentations, and decoy "twin" tiles from level 3.

2. Augmentation Lab
   - Sliders for every augmentation with a live original/augmented view
     and the live affine matrix.

3. How it works
   - Theory, formulas for each augmentation, and the scoring rules.

AUGMENTATIONS IMPLEMENTED (14)
------------------------------
Geometric:   rotation, horizontal flip, vertical flip, zoom/crop, shear,
             translation. All are combined into ONE affine matrix:
             M = T(c+t) . R(theta) . Sh(k) . S(s) . F(fx,fy) . T(-c)
Photometric: brightness, contrast, hue shift, grayscale, blur
             (3-pass box blur approximating Gaussian), Gaussian noise,
             cutout (random erasing), colour inversion.

IMPLEMENTATION
--------------
Single HTML file, plain JavaScript and HTML5 Canvas, no libraries.
All pixel operations (blur, noise, hue rotation, contrast, etc.) are
written from scratch on raw image data.
