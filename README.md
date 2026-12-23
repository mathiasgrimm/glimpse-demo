# Glimpse demo

This repository shows how [Glimpse](https://glimpseimg.com) optimizes the images of a project with GitHub Actions.

1. Someone adds wallpapers in a pull request and merges it.
2. Glimpse opens a pull request with smaller images. The filenames and formats stay the same.
3. You open that pull request in [Glimpse Compare](https://glimpseimg.com/compare) and look at each image before and after.

Look at the open pull request "Optimize images" to try it.

## The images

- `wallpapers/`: mostly photos from Unsplash, cropped to 3840 x 2160 and exported as JPEG at quality 98. `neon-grid.jpg` is a drawing with thin colored lines, which JPEG does not keep well. It is a good image to reject. Files that are already compressed more save less.
- `previews/`: drawn desktop previews as PNG. They are not screenshots of a real desktop.

See [CREDITS.md](CREDITS.md) for the photographers. The photos are here only to demonstrate Glimpse. Please download them from Unsplash if you want to use them.
