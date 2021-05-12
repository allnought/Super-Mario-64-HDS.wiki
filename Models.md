# Models List
This is not a conclusive list of models, it's just some of the ones I end up using the most, and a quick overview of them, but a surprisingly large part of upscaling comes from knowing when to use what models, and what the different ones are good for. This is not a 100% accurate list either, this is simply based on what models I use, and what I know of them, if you see anything wrong, then please feel free to correct me.
## Cleanup Models
A lot of textures have compression artifacts such as [dithering](https://en.wikipedia.org/wiki/Dither) or [banding](https://en.wikipedia.org/wiki/Colour_banding), these artifacts can significantly make textures harder to upscale, but luckily, there are many models out there designed to combat this.
### Jaywreck
This is a 1x model by N00MKRAD, it's meant to fight JPEG compression artifacts, but it's good at compression in general. It can often be a bit too much for most images that only have minor compression, and is not often the best cleanup model there is, but it has its use cases.

![](https://i.imgur.com/uym5kv3.png)

[Download!](https://icedrive.net/1/43GNBihZyi)

### DitherDeleter
Ditherdeleter is a 1x model by Mutin Choler, it's been the best I could find for about 30% of textures I've cleaned up, it can be a bit excessive at times, but if it's a relatively heavily noised image like the one below, it's the one I would recommend.

![](https://i.imgur.com/AMm138M.png)

[Download!](https://drive.google.com/drive/u/1/folders/1XKREcpHnaYz_dcmkMPDbyETcXzDcQsR2)

### Bandagesmooth
Bandagesmooth is a 1x model by Mutin Choler, it's designed to remove banding, and it's good at pictures with minor compression, it's at a level where it's not excessive enough to ruin a lot of textures, but still strong enough to properly prepare most textures before upscaling. But it's not the most optimal one for textures with more heavy compression.

![](https://i.imgur.com/8tMTZXC.png)

[Download!](https://drive.google.com/drive/folders/1WD2RqtER_jk0QkPFUySeXhDV2aAO8_nr)

## Pixel Art and Smooth Upscaling
These are upscalers that usually provide some smooth and often cartoony looking results, while also more or less preserving all original details, and adding very few.

### Pixelperfect
This is a 4x model Mutin Choeler that's probably the definition of this category, it somehow manages to make almost all textures preserve their original identity while also smoothing them out a whole lot, it doesn't add any new detail, but somehow manages to preserve all original detail in a higher resolution. But its greatest weakness is also its greatest strength, it just makes the same image but at a higher resolution, there is nothing new about it, and it doesn't add extra stuff to the image to compensate for the higher resolution, so they often feel quite empty.

![](https://i.imgur.com/yMKGfkn.png)

[Download!](https://drive.google.com/drive/u/1/folders/1C82o6p9jXzOZIZtMHeVXFW8BYV0s10FA)

### Fatalpixels
This model is a 4x model by Twittman that is kind of similar to PixelPerfect, but it tries to sharpen edges more and add more detail, it's not going to be optimal for something like a painting, or another simplistic surface, but it manages to sharpen and add more detail where Pixelperfect fails to do so, so just these two models should cover quite a lot of ground.

![](https://i.imgur.com/eQzyRRa.png)

[Download!](https://de-next.owncube.com/index.php/s/ECsEHxdoYCnFsZA)

### Digipaint
Digipaint is a 4x model by TheAtheistGod, it's meant for upscaling paintings and taking stuff like brush strokes into account, it's generally very similar to PixelPerfect, but it gives the picture a more painted aesthetic, which can be both a plus or a minus. It usually looks less sharp than Pixelperfect, but it gives a nice painted aesthetic that makes it favourable to use at a later point in upscaling.

![](https://i.imgur.com/tWBwmzg.png)

[Download!](https://drive.google.com/file/d/103MX2bvd3GW0MYpC53ABU5VYY6v1t99Y/view)

### BSRGAN
BSRGAN is a 4x model by cszn, Me putting it in this category will probably be pretty controversial, it's kind of an everything upscaler, but it works fairly well for pixel art, and is so smooth that I wouldn't feel comfortable putting it in any other categories. It's a model that's good for not just pixel art and stuff, but also a bunch of other stuff. It's a very innovative model and ahead of most other models in a lot of ways, but it can also be a bit unpredictable, it's good to try it out regularly, but it also is often bad at pixel art and smooth textures, but also isn't too good at photorealistic stuff, but it's decent at stuff in-between.

![](https://i.imgur.com/NaNWPLl.png)

[Download!](https://github.com/cszn/BSRGAN)