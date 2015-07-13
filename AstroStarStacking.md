# Astro Star Stacking

**CURRENT VERSION: 0.4**

This script takes 2 directories, one of star images, one of black images, and creates a single, low-noise star image.  It averages the black images, subtracts this from each star image, aligns the star images and averages the aligned images.

## Pre-requisites
* hugin
* dcraw
* imagemagick

## Usage

* create `blackframes` directory
* copy black images into this directory
* create `starframes` directory
* copy star images into this directory
* copy `astro_star_stacking.sh` into base directory

'astro_star_stacking.sh
./blackframes
./blackframes/b1.CR2
./blackframes/b2.CR2
./blackframes/...
./starframes
./starframes/s1.CR2
./starframes/s2.CR2
./starframes/...`

Run `astro_star_stacker.sh`

