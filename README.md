# Pixel Portrait

A childhood photo turned into a 20x20 pixel art portrait, drawn with pure CSS.

[Live demo](https://bry-ly.github.io/pixel-portrait/)

![Original photo](img/me.jpg)
![Pixel art result](img/pixel_img.png)

## How it works

The whole portrait is one `20px` by `20px` element. Every pixel is a `box-shadow` entry in `assets/style.css`, placed on a 20px grid with its own color. No canvas, no JavaScript, no image files in the portrait.

The page has a button to switch between the pixel art and the original photo for comparison.

## Files

- `index.html` - the page, a container, the single `#canvas` element and the photo toggle
- `assets/style.css` - layout plus the full set of pixel shadows
- `img/me.jpg` - the source photo
- `img/pixel_img.png` - reference render of the pixel grid

## View it locally

Open `index.html` in a browser. There is no build step.
