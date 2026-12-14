---
layout: default
title: "Comparing Tonemapping Algorithms for HDR Imaging"
---

### Introduction

In this blog post, I'm going to compare three different tonemapping algorithms for high dynamic range (HDR) imaging. An HDR radiance map stores linear light intensities across several orders of magnitude, capturing both bright light sources and deep shadows in the same image. Standard 8-bit displays can only show integer values from 0 to 255, so we cannot display an HDR image directly without clipping highlights or crushing shadows.

Tonemapping operators (TMOs) solve this problem by compressing the wide HDR luminance range into a displayable low dynamic range (LDR) image while trying to keep both global contrast and local detail intact. In general, *global* operators apply a single tone curve across the entire image, which makes them fast and free of spatial halo artifacts, while *local* operators adapt compression to each pixel's neighborhood, which can preserve finer contrast at a higher computational cost.

### Algorithms and Sources

I chose three classic tonemapping algorithms from the literature and used their open-source implementations in OpenCV (`opencv-python` 5.1.0) [5]. All three live in OpenCV's `photo` module (`modules/photo/src/tonemap.cpp`), which lets me compare them in a single Python pipeline without reimplementing them from scratch.

#### Adaptive Logarithmic Mapping for Displaying High Contrast Scenes by Drago et al. (2003) [1]

Drago's method is a spatially uniform (global) operator built on the Weber-Fechner observation that human brightness perception is roughly logarithmic. Using a fixed logarithm base across the entire image creates a trade-off. A small base such as $$\log_2$$ rises steeply and keeps strong contrast in dark and midtone regions, while a large base such as $$\log_{10}$$ strongly compresses extreme highlights at the cost of making dark areas look dull.

Drago et al. combine both behaviors by adapting the logarithm base per pixel between 2 and 10 depending on pixel radiance. First, each pixel's world luminance $$L_w$$ and the scene maximum $$L_{w\max}$$ are divided by the world adaptation luminance $$L_{wa}$$ (the logarithmic average of scene luminance). Then a Perlin-Hoffert bias power function, $$\mathrm{bias}_b(t) = t^{\log(b)/\log(0.5)}$$, interpolates the logarithm base smoothly across the scene. Given display maximum luminance $$L_{d\max}$$ (set to $$100\ \mathrm{cd/m^2}$$ in the paper), the mapped display luminance is

$$L_d = \frac{L_{d\max} \cdot 0.01}{\log_{10}(L_{w\max} + 1)} \cdot \frac{\log(L_w + 1)}{\log\!\left(2 + \left(\left(\frac{L_w}{L_{w\max}}\right)^{\frac{\log(b)}{\log(0.5)}}\right) \cdot 8\right)}$$

The bias parameter $$b$$ (useful range $$0.5$$ to $$1.0$$) controls the balance between shadow visibility and highlight compression. Lower values of $$b$$ keep the logarithm base closer to 2 across dark and midtone pixels, brightening dark details (with highlight clamping occurring below $$b = 0.7$$), while higher values push the base toward 10 sooner for stronger compression. Based on their user study, Drago et al. recommend $$b = 0.85$$ as a balanced default.

For the evaluation, I used OpenCV's `cv2.createTonemapDrago(gamma=1.0, saturation=1.0, bias=0.85)` [5].

#### Dynamic Range Reduction Inspired by Photoreceptor Physiology by Reinhard and Devlin (2005) [2]

OpenCV's `cv2.createTonemapReinhard` implements the photoreceptor tone reproduction operator of Reinhard and Devlin (2005) [2], which followed Reinhard et al.'s earlier photographic operator (2002) [4]. Instead of modeling darkroom dodging-and-burning, this operator models light and chromatic adaptation directly at the retinal photoreceptors (rods and cones) using a modified Naka-Rushton response equation (derived from Hood et al.).

$$V = \frac{I}{I + \sigma(I_a)}, \qquad \sigma(I_a) = (f I_a)^m$$

Here $$I$$ is the input channel intensity, $$V \in [0, 1]$$ is the compressed photoreceptor output, and $$\sigma(I_a)$$ is the semi-saturation term controlled by adaptation level $$I_a$$, intensity multiplier $$f = \exp(-f')$$, and contrast exponent $$m$$. The contrast exponent $$m$$ is initialized automatically from the scene's log-luminance key $$k = (L_{\max} - L_{\mathrm{av}}) / (L_{\max} - L_{\min})$$ as $$m = 0.3 + 0.7 k^{1.4}$$, which keeps the operator independent of absolute radiance units.

Instead of computing an expensive spatial neighborhood average for $$I_a$$ (which can introduce ringing), Reinhard and Devlin compute $$I_a$$ by interpolating between pixel intensity and global scene averages, and between luminance and per-channel intensities.

$$I_a^{\mathrm{local}} = c I_{r|g|b} + (1 - c) L, \qquad I_a^{\mathrm{global}} = c I_{r|g|b}^{\mathrm{av}} + (1 - c) L^{\mathrm{av}}$$

$$I_a = a I_a^{\mathrm{local}} + (1 - a) I_a^{\mathrm{global}}$$

Three OpenCV parameters map directly to this formulation. `intensity` ($$f' \in [-8, 8]$$, default `0.0`) shifts overall brightness, `light_adapt` ($$a \in [0, 1]$$) blends global scene adaptation (`0`) and pixel-based adaptation (`1`), and `color_adapt` ($$c \in [0, 1]$$) blends luminance-only adaptation (`0`, no chromatic adaptation) and independent channel adaptation (`1`, von Kries-style color cast removal).

For the evaluation, I used `cv2.createTonemapReinhard(gamma=1.0, intensity=0.0, light_adapt=0.8, color_adapt=0.0)` [5].

#### A Perceptual Framework for Contrast Processing of High Dynamic Range Images by Mantiuk et al. (2006) [3]

Mantiuk's method operates in a *perceptually linearized contrast domain* instead of mapping pixel intensities directly. Because human vision is sensitive to relative luminance ratios (contrast) instead of absolute light levels, compressing contrasts in perceptual space lets the operator reduce huge dynamic range jumps while keeping subtle local textures visible and avoiding polarity-reversal halos.

The framework has four stages. First, it builds a multi-scale Gaussian pyramid of log luminance $$x^k = \log_{10}(L^k)$$ and computes low-pass contrast values between neighboring pixels $$i$$ and $$j$$ at every pyramid level $$k$$.

$$G_{i,j}^k = \log_{10}(L_i^k / L_j^k) = x_i^k - x_j^k$$

Second, it passes each contrast $$G_{i,j}^k$$ through a perceptual *transducer function* $$R = T(G)$$ derived from Whittle's suprathreshold contrast discrimination data, so that one unit in response $$R$$ corresponds to one Just Noticeable Difference (JND). The paper provides the analytical approximation $$T(G) = 54.09288 \cdot G^{0.41850}$$ (OpenCV uses this `0.4185` exponent directly). Third, in this perceptually uniform response space, contrast compression reduces to a simple linear scaling by a factor $$l \in (0, 1)$$ (`scale` in OpenCV).

$$\hat{R}_{i,j}^k = R_{i,j}^k \cdot l$$

Applying the inverse transducer $$T^{-1}(\hat{R}_{i,j}^k)$$ yields modified target contrasts $$\hat{G}_{i,j}^k$$. Because $$T$$ is concave, linear scaling in $$R$$-space compresses large contrast jumps strongly while preserving small texture contrasts. Finally, because modified multi-scale contrasts rarely correspond to an exact image, the algorithm reconstructs the output log-luminance image by minimizing the least-squares objective across all $$K$$ pyramid levels.

$$f(x_1^1, \dots, x_N^1) = \sum_{k=1}^{K} \sum_{i=1}^{N} \sum_{j \in \Phi_i} p_{i,j}^k \left(G_{i,j}^k - \hat{G}_{i,j}^k\right)^2$$

Because constraints span every level of the Gaussian pyramid, the resulting linear system $$A \cdot X = B$$ is not sparse. Mantiuk et al. solve it iteratively using the biconjugate gradient method (OpenCV uses conjugate gradient iterations), which explains why Mantiuk is an order of magnitude slower than Drago and Reinhard.

For the evaluation, I used `cv2.createTonemapMantiuk(gamma=1.0, scale=0.65, saturation=1.0)` [5].

### Difficulties I Faced

The main difficulty I ran into was getting fair and artifact-free brightness from Drago and Mantiuk on scenes with extreme dynamic range. Running them directly on the raw HDR radiance maps produced nearly black images on `nave.hdr` and `rosette.hdr`. Even after brightening the outputs, Mantiuk produced strong red and magenta blotches in the shadows of `memorial.hdr` and `nave.hdr`.

Both problems come from how extreme highlight outliers interact with OpenCV's internal preprocessing. Before tonemapping, OpenCV rescales the entire HDR image by its single brightest pixel into the 0 to 1 range, and then applies a small floor before taking logarithms to avoid taking the log of zero. On a scene like `nave.hdr`, a handful of sunlit window pixels are hundreds of thousands of times brighter than the dim stone interior. Dividing the whole image by that peak pushes most of the church interior below the log floor, so those shadow regions get flattened to a single constant value before Mantiuk even measures local contrast. When colors are later restored from the original RGB ratios, those flattened shadows amplify into reddish-magenta patches.

Clipping the top 0.5% brightest outlier pixels of each HDR image before tonemapping prevented the shadows from collapsing below the log floor and removed Mantiuk's red artifacts completely. Finally, because bright windows still left 99% of Drago and Mantiuk pixels in the dark lower part of the output range, I kept all three operators in linear space, scaled each output so its 99th percentile maps to white (1% white-point clipping), and applied standard display gamma (2.2) at the end.

### Experiments and Results

I evaluated all three algorithms on six public `.hdr` radiance maps from Paul Debevec's HDR archive [6] (`groveC.hdr`, `groveD.hdr`, `memorial.hdr`, `nave.hdr`, `rosette.hdr`, and `vinesunset.hdr`) and one HDR image captured with my iPhone 15. The public scenes cover both extreme indoor church interiors spanning four to six orders of magnitude and outdoor foliage and sunset scenes with gentler dynamic range.

I kept one fixed parameter set across all seven scenes so the visual differences reflect each operator's behavior without per-image hand tuning. Everything runs in a fresh Python virtual environment (`.venv`) with two commands.

```bash
.venv/bin/python build_phone_hdr.py
.venv/bin/python run_tonemapping.py
```

#### Running Times

I measured the running times of `tonemapper.process(hdr)` on my MacBook Air with an Apple M3 chip using `time.perf_counter()`. Each value in the table below is the mean of 3 timed runs after 1 warmup call to exclude one-time buffer allocation.

**Table 1:** *Mean running time in milliseconds of each tonemapping operator on each scene.*

| Scene | Resolution | Drago (ms) | Reinhard (ms) | Mantiuk (ms) |
| --- | --- | --- | --- | --- |
| `groveC` | 720x480 | 1.91 | 2.33 | 20.62 |
| `groveD` | 720x480 | 2.62 | 1.62 | 18.96 |
| `memorial` | 512x768 | 1.99 | 2.22 | 16.13 |
| `nave` | 720x480 | 1.60 | 1.65 | 21.15 |
| `rosette` | 720x480 | 1.40 | 2.04 | 25.65 |
| `vinesunset` | 720x480 | 1.73 | 2.06 | 19.31 |
| `iphone15` | 4032x2268 | 47.19 | 49.95 | 1000.83 |

As expected from their formulations, Drago and Reinhard are very fast (1.4 to 2.6 ms on 0.35 MP images and under 50 ms on the 9.1 MP iPhone 15 image) because both compute pixel-wise global mappings. Mantiuk is roughly 10x to 20x slower (16 to 26 ms on 0.35 MP images and 1001 ms on 9.1 MP) because of its multi-scale Gaussian pyramid and iterative gradient integration solver.

#### Visual Results

In each comparison figure below, the top row shows the full tonemapped outputs (Drago, Reinhard, and Mantiuk from left to right). On every full image, the yellow rectangle marks Crop 1 and the blue rectangle marks Crop 2, matching the colored borders of the two zoomed rows directly underneath.

![Memorial Church tonemapping comparison](blog_figs/memorial_comparison.png)

**Figure 1:** *Tonemapping comparison on `memorial.hdr`. The yellow and blue boxes drawn on all three full images mark the zoomed regions below. Crop 1 (yellow) zooms into the bright dome skylight, and Crop 2 (blue) zooms into the shadowed archway and steps.*

On `memorial.hdr`, all three operators produce clean, readable interiors. Drago gives crisp, natural contrast across both the skylight grid lines (Crop 1) and the shadowed archway and stairs (Crop 2). Reinhard lifts the shadows slightly brighter across the wooden ceiling and arches while softening the bright dome highlight in Crop 1. Mantiuk preserves the sharpest window mullions inside the bright skylight (Crop 1) and keeps the ceiling trusses clear, with slightly softer black levels in the deepest shadows of Crop 2.

![Rosette tonemapping comparison](blog_figs/rosette_comparison.png)

**Figure 2:** *Tonemapping comparison on `rosette.hdr`. The yellow and blue boxes on all three full images mark the zoomed regions below. Crop 1 (yellow) zooms into the stained glass rosette, and Crop 2 (blue) zooms into the dark stone wall and pillars.*

`rosette.hdr` shows the highlight-versus-shadow contrast behavior of each operator. In Crop 1, Reinhard brightens the stained glass slightly too far so the central yellow panes lose saturation, while Crop 2 shows clean stone and wood texture on the shaded wall. Drago keeps rich colors inside the stained glass while leaving the stone columns clear in Crop 2. Mantiuk delivers the crispest, most saturated stained glass detail in Crop 1, while compressing the fine stone wall contrast slightly more softly in Crop 2.

![Nave tonemapping comparison](blog_figs/nave_comparison.png)

**Figure 3:** *Tonemapping comparison on `nave.hdr`. The yellow and blue boxes on all three full images mark the zoomed regions below. Crop 1 (yellow) zooms into the vaulted ceiling next to the sunlit window, and Crop 2 (blue) zooms into the lower stone arches.*

`nave.hdr` has the widest dynamic range in the test set (roughly six orders of magnitude) because direct sunlight hits the left stained glass window. All three operators reveal the vaulted ceiling (Crop 1), stone arches (Crop 2), and stained glass windows cleanly once the 0.5% specular outlier is clamped. Drago and Reinhard produce crisp architectural contrast with noticeable glare around the bright sunlit window. Mantiuk controls that window glare best and keeps the stained glass colors sharpest, at the cost of lower overall contrast in the vaulted ceiling (Crop 1) and a slight warm tint in the darkest lower corner.

![Grove C tonemapping comparison](blog_figs/groveC_comparison.png)

**Figure 4:** *Tonemapping comparison on `groveC.hdr`. The yellow and blue boxes on all three full images mark the zoomed regions below. Crop 1 (yellow) zooms into the backlit eucalyptus trunks, and Crop 2 (blue) zooms into the shaded forest floor.*

![Grove D tonemapping comparison](blog_figs/groveD_comparison.png)

**Figure 5:** *Tonemapping comparison on `groveD.hdr`. The yellow and blue boxes on all three full images mark the zoomed regions below. Crop 1 (yellow) zooms into backlit foliage, and Crop 2 (blue) zooms into bark texture in shadow.*

On the outdoor eucalyptus scenes (`groveC.hdr` and `groveD.hdr`), all three operators produce clean, bright renderings with sharp bark and ground texture and no halo artifacts around the trunks. Drago and Reinhard look very close on both scenes, while Mantiuk gives slightly softer shadow contrast in the dark background foliage of `groveC` Crop 2.

![Vine Sunset tonemapping comparison](blog_figs/vinesunset_comparison.png)

**Figure 6:** *Tonemapping comparison on `vinesunset.hdr`. The yellow and blue boxes on all three full images mark the zoomed regions below. Crop 1 (yellow) zooms into the central pine tree against the sunset horizon, and Crop 2 (blue) zooms into the left tree silhouette and dusk clouds.*

All three operators perform cleanly on `vinesunset.hdr` because its radiance span (median 4.8 to max 78.5) is modest. Drago and Mantiuk preserve saturated orange and pink sunset bands in Crop 1 with crisp pine needle edges and no haloing, while Reinhard produces a slightly brighter and softer sky transition.

### Results on My Phone's Camera

In this section, I show how the three tonemapping algorithms perform on an HDR radiance map built from a bracketed sequence captured with my own phone.

#### Capture Setup

I captured the exposure bracket with an **Apple iPhone 15** fixed on a tripod in front of the METU Computer Engineering department building using the 3rd-party app `ProCamera` [8]. ISO stayed locked at 100 across all 12 frames while shutter speed stepped from `1/2024 s` (`0.000494 s`) up to `1.0 s` in roughly 1-stop increments (about 11 EV total span) at full 4032x2268 resolution. The original HEIC captures were exported to JPEG (`0.jpg` through `11.jpg`) with EXIF shutter speed and camera tags preserved.

![All 12 iPhone 15 bracketed exposures](blog_figs/iphone15_exposures.png)

**Figure 7:** *All 12 bracketed iPhone 15 exposures ordered from shortest (`0.0004941 s`, top left) to longest (`1 s`, bottom right). Short exposures hold sky and foliage highlights, while long exposures lift foreground shadows and clip the bright sky to white.*

To build `iphone15.hdr`, `build_phone_hdr.py` first aligns the 12 frames using Ward's Median Threshold Bitmap algorithm (`cv2.createAlignMTB`) [7] to correct any sub-pixel shift between shots. I did not apply per-pixel deghosting. Inspecting Figure 7 shows a pedestrian walking across the background path during the middle frames (`4.jpg` through `8.jpg`) and slight wind in the leaves. Because the pedestrian appears in only a small subset of the 12 exposures while the other frames observe the static background, the merged HDR radiance map shows almost no visible ghosting.

Next, I recovered the per-channel camera response function (CRF) using OpenCV's `cv2.createCalibrateDebevec` (Debevec and Malik, 1997 [6]) on all 12 frames and merged the linear radiance map with `cv2.createMergeDebevec`.

![Recovered iPhone 15 camera response function](blog_figs/iphone15_crf.png)

**Figure 8:** *Recovered Red, Green, and Blue camera response curves for the Apple iPhone 15 using Debevec's method. The horizontal axis shows log exposure (`ln(E)`), and the vertical axis shows 8-bit JPEG pixel value (0 to 255).*

The recovered curves follow the expected monotonic trend overall, with small non-monotonic wiggles between pixel values 180 and 240. This happens because modern iPhone JPEG processing applies local tone adjustments (Smart HDR) instead of a single fixed global response curve, and slight wind motion in the foliage introduces sample noise across exposures.

#### Tonemapping Results

![Tonemapping comparison on the iPhone 15 HDR image](blog_figs/iphone15_comparison.png)

**Figure 9:** *Tonemapping comparison on `iphone15.hdr` (4032x2268). The yellow and blue boxes on all three full images mark the zoomed regions below. Crop 1 (yellow) zooms into tree branches against the bright sky and building, and Crop 2 (blue) zooms into shadowed foreground leaves and soil.*

With 99th-percentile white-point normalization in place, all three operators produce bright, clean, artifact-free results on `iphone15.hdr` with no haloing around the trunks or fine branches.

Drago delivers punchy, natural contrast across the full scene, keeping rich greens and clean separation between the red leaves and dark soil in Crop 2 while holding slightly brighter highlights in Crop 1. Reinhard lifts the midtones and shadows evenly, showing very clear foliage detail in Crop 2 with a slightly softer sky and canopy transition in Crop 1. Mantiuk performs much better on this moderate-dynamic-range outdoor capture than on the extreme church interiors, preserving crisp bark and branch micro-contrast in Crop 1 and natural, controlled shadows in Crop 2.

### Conclusion

In this blog post, I compared three open-source HDR tonemapping algorithms from OpenCV (Drago, Reinhard, and Mantiuk) across six public Debevec radiance maps and a 12-exposure iPhone 15 capture.

**Table 2:** *Qualitative and runtime comparison across the three evaluated operators.*

| Criterion | Drago (2003) | Reinhard & Devlin (2005) | Mantiuk (2006) |
| --- | --- | --- | --- |
| Highlight preservation | Strong across all scenes | Slightly washes out bright stained glass and skylights | Best highlight sharpness and least window glare |
| Shadow visibility | Strong and natural | Brightest and crispest shadows on extreme interiors | Clean shadows with slightly softer black contrast |
| Artifacts | Natural contrast, no halos | Slight bloom around extreme sunlit windows | Sensitive to OpenCV's `1e-4` log floor without outlier clamping |
| Speed (0.35 MP / 9.1 MP) | 1.4-2.6 ms / 47 ms | 1.6-2.3 ms / 50 ms | 16-26 ms / 1001 ms |

Overall, Drago gave the best balance of speed, natural contrast, and highlight-shadow preservation across both the Debevec scenes and my iPhone 15 capture. Reinhard was equally fast and lifted deep shadows cleanly on high-contrast interiors, with slightly softer bright highlights. Mantiuk preserved the sharpest detail in bright windows (`memorial`, `rosette`, `nave`) and crisp local texture on the iPhone 15 scene, though it required careful input outlier clamping to work around OpenCV's `1e-4` log floor and ran roughly 20x slower than the two global operators.

### References

1. Drago, F., Myszkowski, K., Annen, T., & Chiba, N. (2003). Adaptive Logarithmic Mapping for Displaying High Contrast Scenes. *Computer Graphics Forum*, 22(3), 419–426.
2. Reinhard, E., & Devlin, K. (2005). Dynamic Range Reduction Inspired by Photoreceptor Physiology. *IEEE Transactions on Visualization and Computer Graphics*, 11(1), 13–24.
3. Mantiuk, R., Myszkowski, K., & Seidel, H.-P. (2006). A Perceptual Framework for Contrast Processing of High Dynamic Range Images. *ACM Transactions on Applied Perception*, 3(3), 286–308.
4. Reinhard, E., Stark, M., Shirley, P., & Ferwerda, J. (2002). Photographic Tone Reproduction for Digital Images. *ACM Transactions on Graphics*, 21(3), 267–276.
5. OpenCV `photo` module HDR tonemapping documentation and source code (`tonemap.cpp`): <https://docs.opencv.org/4.x/d6/df5/group__photo__hdr.html>
6. Debevec, P. E., & Malik, J. (1997). Recovering High Dynamic Range Radiance Maps from Photographs. In *Proceedings of SIGGRAPH 97*, pp. 369–378. Radiance maps: <https://www.pauldebevec.com/Research/HDR/#radiancemaps>
7. Ward, G. (2003). Fast, Robust Image Registration for Compositing High Dynamic Range Photographs from Hand-Held Exposures. *Journal of Graphics Tools*, 8(2), 17–30.
8. ProCamera app: <https://www.procamera-app.com/>
