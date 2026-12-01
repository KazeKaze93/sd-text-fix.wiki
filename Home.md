# Text Fix

Text Fix replaces the gibberish text an image model draws on clothes, signs and equipment, without opening an image editor. It finds the text, erases it, and writes your text in the same spot, with the same size, slant, bend and color, lit the way the surface under it is lit. A light inpainting pass with your loaded model then blends the letters into the surface.

It is for people who generate images in Stable Diffusion web UIs or ComfyUI and want readable lettering on vests, storefronts, hoodies and similar surfaces.

![Three images as generated, and the same images with the text fixed](https://raw.githubusercontent.com/KazeKaze93/sd-text-fix/main/docs/images/hero.jpg)

**Supported hosts.** One repository, two hosts:

- AUTOMATIC1111, Forge and reForge, as an extension
- ComfyUI, as a custom node

**Status.** MVP, in active development. It works, but the search still misses some text and finds some that is not there. See the [roadmap](https://github.com/KazeKaze93/sd-text-fix/blob/main/ROADMAP.md).

## Pages

- [[Installation]]: requirements, install and update on both hosts
- [[Getting Started]]: the first fix, and a tour of the editor
- [[Editing Lines]]: several lines, handles, blocks, erasing, paths and warping
- [[Letters and Look]]: fonts, colors, outline, shadow, materials, the surface
- [[Finding Text and Automation]]: the neural detector, the auto mode, a whole folder, known limits
- [[Model Pass]]: blending the letters in with img2img inpainting
- [[ComfyUI]]: the `Text Fix` and `Text Fix Blend` nodes

## Links

- [Releases](https://github.com/KazeKaze93/sd-text-fix/releases)
- [Discussions](https://github.com/KazeKaze93/sd-text-fix/discussions)
- [Issues](https://github.com/KazeKaze93/sd-text-fix/issues)

## For developers

Developer documentation lives in the repository:

- [docs/ARCHITECTURE.md](https://github.com/KazeKaze93/sd-text-fix/blob/main/docs/ARCHITECTURE.md): the layers, and how text is found, erased and written
- [docs/DEVELOPMENT.md](https://github.com/KazeKaze93/sd-text-fix/blob/main/docs/DEVELOPMENT.md): code layout, building the editor, reloading and checking a change
