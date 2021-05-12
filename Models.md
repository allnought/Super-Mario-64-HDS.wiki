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