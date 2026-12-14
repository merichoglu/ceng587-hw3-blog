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

Drago's method is a fast global operator built around the observation that human luminance perception is roughly logarithmic. Using a fixed logarithm base across the whole image creates a trade-off. A small base such as $$\log_2$$ keeps good contrast in dark and midtone regions, while a large base such as $$\log_{10}$$ compresses extreme highlights strongly at the cost of making dark regions look dull.

Drago et al. address this by smoothly interpolating the logarithm base between 2 and 10 depending on each pixel's radiance relative to the scene's maximum luminance $$L_{w,\max}$$. A user-chosen bias parameter $$b \in (0, 1)$$ shapes the interpolation curve through a Perlin-style bias function. Given world luminance $$L_w(x, y)$$ and maximum display luminance $$L_{d,\max}$$, the mapped display luminance is

$$L_d(x, y) = \frac{L_{d,\max} \cdot 0.01}{\log_{10}(L_{w,\max} + 1)} \cdot \frac{\log(L_w(x, y) + 1)}{\log\!\left(2 + 8 \left(\frac{L_w(x, y)}{L_{w,\max}}\right)^{\frac{\log(b)}{\log(0.5)}}\right)}$$

Higher values of $$b$$ push more of the output range toward dark and midtone details while compressing bright highlights more aggressively. After mapping luminance, RGB color channels are scaled proportionally with an optional saturation exponent.

For the evaluation, I used OpenCV's `cv2.createTonemapDrago(gamma=1.0, saturation=1.0, bias=0.85)` [5], where `bias=0.85` is the default value recommended in the original paper.

#### Photographic Tone Reproduction for Digital Images by Reinhard et al. (2002) [2]

Reinhard's operator takes inspiration from Ansel Adams' Zone System in traditional film photography. It first estimates the overall brightness (key) of the scene using the log-average luminance

$$\bar{L}_w = \exp\!\left(\frac{1}{N} \sum_{x, y} \log(\delta + L_w(x, y))\right)$$

where $$\delta$$ is a small constant added to avoid taking the logarithm of zero. World luminances are then scaled relative to $$\bar{L}_w$$ and passed through a smooth sigmoidal compression curve that preserves midtone contrast while rolling off extreme highlights asymptotically toward 1.

OpenCV's `cv2.createTonemapReinhard` implements the photoreceptor extension of this model by Reinhard and Devlin (2005) [4]. Each color channel $$I_c(x, y)$$ is mapped with a Naka-Rushton style response curve

$$I'_c(x, y) = \frac{I_c(x, y)}{I_c(x, y) + \sigma_c(x, y)}$$

where the semi-saturation term $$\sigma_c(x, y)$$ blends global channel averages, global luminance, and local pixel values. Three parameters control the behavior. `intensity` shifts overall exposure (in the range `[-8, 8]`), `light_adapt` controls how much adaptation relies on the local pixel versus the global scene (`0` is purely global and `1` is purely local), and `color_adapt` controls whether channels adapt independently (`0`) or strictly through luminance (`1`).

For the evaluation, I used `cv2.createTonemapReinhard(gamma=1.0, intensity=0.0, light_adapt=0.8, color_adapt=0.0)` [5].

#### A Perceptual Framework for Contrast Processing of High Dynamic Range Images by Mantiuk et al. (2006) [3]

Mantiuk's method takes a different route by working in the *perceptual contrast (gradient) domain* instead of mapping pixel intensities directly. Because the human visual system responds primarily to local contrast ratios, compressing gradients directly lets the operator reduce large global luminance jumps while keeping small local textures visible.

The algorithm works in four stages. First, it converts linear luminance $$L$$ into a perceptually uniform response $$R(L)$$ so that equal steps in $$R$$ correspond roughly to equal perceived contrast across bright and dark regions. Second, it builds a multi-scale Gaussian pyramid of $$R$$ and computes local contrast gradients $$G_k$$ between neighboring pixels at every scale $$k$$. Third, it scales those gradients by a contrast factor $$s$$,

$$\hat{G}_k = G_k \cdot s$$

which attenuates large dynamic range steps across the pyramid. Finally, it reconstructs the display log-luminance image by solving a large sparse least-squares system (using an iterative conjugate gradient solver) whose gradients best match the scaled target gradients $$\hat{G}_k$$. Because of this multi-scale pyramid and iterative solver, Mantiuk is a true local contrast operator and is much slower than Drago and Reinhard.

For the evaluation, I used `cv2.createTonemapMantiuk(gamma=1.0, scale=0.65, saturation=1.0)` [5], where `scale=0.65` is the contrast compression factor.

### Difficulties I Faced

I ran into three practical issues while setting up and running the comparison.

First, OpenCV's `cv2.imread` failed to load `groveC.hdr` and `groveD.hdr` from Paul Debevec's archive with `RGBE bad file format: missing image size specifier`. Inspecting the raw file headers showed that both files store scanlines with the Radiance resolution line `+X 480 +Y 720`, while OpenCV's `rgbe.cpp` parser only accepts `-Y <height> +X <width>`. To fix this without adding another library, I wrote a small `load_hdr` helper in `run_tonemapping.py` that rewrites `+X W +Y H` to `-Y W +X H` in memory and decodes the buffer with `cv2.imdecode`. My first version also rotated the decoded image 90 degrees counterclockwise, which turned the trees sideways, so removing that rotation restored the upright 720x480 images.

Second, calling Drago and Mantiuk directly on the raw `.hdr` files produced nearly black outputs on `nave.hdr` and `rosette.hdr`, and when stretched back up, Mantiuk showed severe red-magenta blotches in the shadows of `memorial.hdr` and `nave.hdr`. Inspecting OpenCV's source code (`modules/photo/src/tonemap.cpp`) revealed the exact cause. All three operators first call `TonemapImpl(1.0)` to normalize the input linearly by `(src - min) / (max - min)` into `[0, 1]`, and then call `log_()`, which hard-clamps every pixel below `1e-4` to `1e-4`. On `nave.hdr`, the median radiance is `0.018` while the maximum specular pixel is `4672`, so dividing by `max` pushes the median down to `3.8e-6`. Over half the image was clamped flat to `1e-4` before Mantiuk even computed a gradient, and dividing back by the tiny unclamped luminance inside `mapLuminance` blew up the RGB ratios into red patches. Clamping the top 0.5% specular outliers of each input HDR (`np.minimum(hdr, np.percentile(hdr, 99.5))`) before calling all three operators eliminated the shadow clamping and red artifacts completely. In addition, because Drago and Mantiuk still map 99% of pixels below `0.2` to `0.3` on scenes with bright windows, I ran all three operators at `gamma=1.0`, applied uniform 99th-percentile white-point normalization (1% white-point clipping), and applied display gamma $$x^{1/2.2}$$ afterward.

Third, when plotting the camera response function for my phone capture, `cv2.createCalibrateDebevec` returned linear exposure values ($$\exp(g(Z))$$) instead of log exposure. Taking `np.log` of the returned response array produced the standard log-exposure curve.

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

| Criterion | Drago (2003) | Reinhard (2002) | Mantiuk (2006) |
| --- | --- | --- | --- |
| Highlight preservation | Strong across all scenes | Slightly washes out bright stained glass and skylights | Best highlight sharpness and least window glare |
| Shadow visibility | Strong and natural | Brightest and crispest shadows on extreme interiors | Clean shadows with slightly softer black contrast |
| Artifacts | Natural contrast, no halos | Slight bloom around extreme sunlit windows | Sensitive to OpenCV's `1e-4` log floor without outlier clamping |
| Speed (0.35 MP / 9.1 MP) | 1.4-2.6 ms / 47 ms | 1.6-2.3 ms / 50 ms | 16-26 ms / 1001 ms |

Overall, Drago gave the best balance of speed, natural contrast, and highlight-shadow preservation across both the Debevec scenes and my iPhone 15 capture. Reinhard was equally fast and lifted deep shadows cleanly on high-contrast interiors, with slightly softer bright highlights. Mantiuk preserved the sharpest detail in bright windows (`memorial`, `rosette`, `nave`) and crisp local texture on the iPhone 15 scene, though it required careful input outlier clamping to work around OpenCV's `1e-4` log floor and ran roughly 20x slower than the two global operators.

### References

1. Drago, F., Myszkowski, K., Annen, T., & Chiba, N. (2003). Adaptive Logarithmic Mapping for Displaying High Contrast Scenes. *Computer Graphics Forum*, 22(3), 419–426.
2. Reinhard, E., Stark, M., Shirley, P., & Ferwerda, J. (2002). Photographic Tone Reproduction for Digital Images. *ACM Transactions on Graphics*, 21(3), 267–276.
3. Mantiuk, R., Myszkowski, K., & Seidel, H.-P. (2006). A Perceptual Framework for Contrast Processing of High Dynamic Range Images. *ACM Transactions on Applied Perception*, 3(3), 286–308.
4. Reinhard, E., & Devlin, K. (2005). Dynamic Range Reduction Inspired by Photoreceptor Physiology. *IEEE Transactions on Visualization and Computer Graphics*, 11(1), 13–24.
5. OpenCV `photo` module HDR tonemapping documentation and source code (`tonemap.cpp`): <https://docs.opencv.org/4.x/d6/df5/group__photo__hdr.html>
6. Debevec, P. E., & Malik, J. (1997). Recovering High Dynamic Range Radiance Maps from Photographs. In *Proceedings of SIGGRAPH 97*, pp. 369–378. Radiance maps: <https://www.pauldebevec.com/Research/HDR/#radiancemaps>
7. Ward, G. (2003). Fast, Robust Image Registration for Compositing High Dynamic Range Photographs from Hand-Held Exposures. *Journal of Graphics Tools*, 8(2), 17–30.
8. ProCamera app: <https://www.procamera-app.com/>
