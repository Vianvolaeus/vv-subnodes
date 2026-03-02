<p align="center">
    <img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/banners/subnodes.png" alt="vv subnodes header" /></a>
</p>

---

### A selection of handy toolkit nodes, for streamlining, adding & extending SD/SP functionality.

---

# Installation

<img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/misc/Painter.png" alt="painter pixel logo" width="64" height="64" align="left" />

### Substance Painter

<details>
<summary> <b>"Click to view guide..."</b></summary>

<br>

- **Download the latest [Release](https://github.com/Vianvolaeus/vv-subnodes/releases) and either:** 

    - save it to an existing library / shelf
    - add the downloaded folder(s) as a [library inside Painter](https://helpx.adobe.com/substance-3d-painter/interface/settings/libraries-configuration.html)

</details>

---


<img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/misc/Designer.png" alt="designer pixel logo" width="64" height="64" align="left" />

### Substance Designer

<details>
<summary> <b>"Click to view guide..."</b></summary>

<br>

- **Download the latest [Release](https://github.com/Vianvolaeus/vv-subnodes/releases) and either:**
    - Add content to an existing library
    - [Add a new library using the downloaded folders](https://helpx.adobe.com/substance-3d-designer/interface/preferences-window/project-settings.html)

- Ensure [content is discoverable](https://helpx.adobe.com/substance-3d-designer/interface/the-library/managing-custom-content-and-filters.html)


</details>

--- 


> [!TIP]
> - ***For Designer - consider setting up a [Filter](https://helpx.adobe.com/substance-3d-designer/interface/the-library/managing-custom-content-and-filters.html)***
>
>    - *Metadata is consistent in these nodes, so should be plenty of filter options.* 
>       - **Advise using:**
>           - Author: *VIANVOLAEUS*
>           - Label: *contains "VV"*

---

## "I don't have Designer or Painter..."

- You can still use everything here (for free!) using [*Substance Player*](https://helpx.adobe.com/substance-3d-player/home.html) - a standalone environment for using Substance filters / materials / etc.
    - Also working on another solution :) 

# Nodes

<details>
<summary><b>Content Tags</b></summary>
<hr>
<table>
  <tr>
    <td valign="top"><img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/tags/color.png" alt="Color" width="192" /></td>
    <td valign="top"><strong>Color</strong><br>Accepts color inputs, and/or generates Color outputs.</td>
  </tr>
  <tr>
    <td valign="top"><img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/tags/greyscale.png" alt="Greyscale" width="192" /></td>
    <td valign="top"><strong>Greyscale</strong><br>Accepts color inputs, and/or generates Greyscale outputs.<br>In Painter; these are compatible with / usable as Masks. </td>
  </tr>
  <tr>
    <td valign="top"><img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/tags/sbs.png" alt="SBS" width="192" /></td>
    <td valign="top"><strong>SBS</strong><br>Substance Designer graph (editable).</td>
  </tr>
  <tr>
    <td valign="top"><img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/tags/sbsar.png" alt="SBSAR" width="192" /></td>
    <td valign="top"><strong>SBSAR</strong><br>Substance Archive format (Painter & Designer compatible).</td>
  </tr>
</table>


</details>

---


[comment]: # (VV 2-Pass Soften)
<img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/thumbs/VV 2-Pass Soften.jpg" alt="2pass thumb" width="192" height="192" align="left" />
<img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/gifs/2pass.gif" alt="2pass thumb" width="192" height="192" align="right" />



### VV 2Pass-Soften
<br>
<div style="display:flex;flex-wrap:wrap;gap:24px;align-items:center;">
  <img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/tags/color.png"    alt="Color"    style="width:12.5%" />
  <img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/tags/greyscale.png" alt="Greyscale" style="width:12.5%" />
  <div style="flex-basis:100%;height:0"></div>
  <img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/tags/sbs.png"      alt="SBS"      style="width:12.5%" />
  <img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/tags/sbsar.png"    alt="SBSAR"    style="width:12.5%" />
</div>

<br>
<details>
<summary><b>Description:</b></summary>
<hr>

<h3> Double blur node / soften effect. <br>First pass acts like regular gaussian; second blurs inside original shape limits.  </h3>
<hr>
 
[comment]: # (Parameter description table - enter params, light description)

| Parameter | Description |
| --- | --- |
| First Pass | First pass (shape internal) of soften / blur.  |
| Second Pass | Second pass (guassian, full image) of soften / blur.  |
| Auto Levels | Determines whether or not to Auto Level (normalise values in range of 0-1).  |
| Output Glow Only? | Outputs just the difference between input and output. Greyscale only. |
| Mask Type | Color only - determines how to create a mask from input. |
| Invert Mask | Choose whether or not to invert the generated mask. |


</details>

---

[comment]: # (VV A-B)

<img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/thumbs/VV A-B.jpg" alt="VV A-B" width="192" height="192" align="left" />
<img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/gifs/ab.gif" alt="ab gif" width="192" height="192" align="right" />

### VV A-B
<br>
<div style="display:flex;flex-wrap:wrap;gap:24px;align-items:center;">
  <img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/tags/color.png"    alt="Color"    style="width:12.5%" />
  <img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/tags/greyscale.png" alt="Greyscale" style="width:12.5%" />
  <div style="flex-basis:100%;height:0"></div>
  <img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/tags/sbs.png"      alt="SBS"      style="width:12.5%" />
  <img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/tags/sbsar.png"    alt="SBSAR"    style="width:12.5%" />
</div>
<br>
<details>
<summary><b>Description:</b></summary>
<hr>
<h3> Compare two inputs side by side.<br> Has color / GS toggle.<br> Useful for "before/after" comparisons. </h3>
<hr>

| Parameter | Description |
| --- | --- |
| Mode | Switch input mode between Color and Greyscale. |

</details>

---

[comment]: # (VV Alpha Threshold)

<img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/thumbs/VV Alpha Threshold.jpg" alt="VV Alpha Threshold" width="192" height="192" align="left" />
<img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/gifs/alphathreshold.gif" alt="AT gif" width="192" height="192" align="right" />

### VV Alpha Threshold
<br>
<div style="display:flex;flex-wrap:wrap;gap:24px;align-items:center;">
  <img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/tags/color.png"    alt="Color"    style="width:12.5%" />
  <div style="flex-basis:100%;height:0"></div>
  <img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/tags/sbs.png"      alt="SBS"      style="width:12.5%" />
  <img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/tags/sbsar.png"    alt="SBSAR"    style="width:12.5%" />
</div>
<br>
<details>
<summary><b>Description:</b></summary>
<hr>
<h3> Apply a threshold to the Alpha channel of the input. <br> Parametric controls. </h3>
<hr>

| Parameter | Description |
| --- | --- |
| Threshold | Float value for the threshold effect. |
| Mode | Greater than / GTE / Less than / LTE; etc. Determines how to discard values. | 

</details>

---

[comment]: # (VV Alpha ZeroOne)

<img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/thumbs/VV Alpha ZeroOne.png" alt="VV Alpha ZeroOne" width="192" height="192" align="left" />
<img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/gifs/alphazeroone.gif" alt="alpha 01 gif" width="192" height="192" align="right" />

### VV Alpha ZeroOne
<br>
<div style="display:flex;flex-wrap:wrap;gap:24px;align-items:center;">
  <img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/tags/color.png"    alt="Color"    style="width:12.5%" />
  <div style="flex-basis:100%;height:0"></div>
  <img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/tags/sbs.png"      alt="SBS"      style="width:12.5%" />
  <img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/tags/sbsar.png"    alt="SBSAR"    style="width:12.5%" />
</div>
<br>
<details>
<summary><b>Description:</b></summary>
<hr>
<h3> Flood alpha channel with fixed value. <br> Set to 0 or 1 uniformly.  </h3>
<hr>

| Parameter | Description |
| --- | --- |
| Mode | Set 0 / 1 / Original alpha. |
</details>

---

[comment]: # (VV Cuteify)

<img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/thumbs/VV Cuteify Color.jpg" alt="VV Cuteify" width="192" height="192" align="left" />
<img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/gifs/cuteify.gif" alt="Cuteify gif" width="192" height="192" align="right" />


### VV Cuteify
<br>
<div style="display:flex;flex-wrap:wrap;gap:24px;align-items:center;">
  <img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/tags/color.png"    alt="Color"    style="width:12.5%" />
  <img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/tags/greyscale.png" alt="Greyscale" style="width:12.5%" />
  <div style="flex-basis:100%;height:0"></div>
  <img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/tags/sbs.png"      alt="SBS"      style="width:12.5%" />
  <img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/tags/sbsar.png"    alt="SBSAR"    style="width:12.5%" />
</div>
<br>
<details>
<summary><b>Description:</b></summary>
<hr>
<h3> Rounding, pillowing, softening effect with hard threshold.<br> Very useful for "rounding out" hard edges, alphas, etc. </h3>
<hr>

| Parameter | Description |
| --- | --- |
| Pillowing | Softens hard angles and creates a pillowing effect overall.  |
| Smoothing | Smoothing applied to the entire input / image. Higher values soften the overall result |
| Clip Tweak | Slider value for threshold tweak. If output is "jagged" or looks funky; tweak this. |
| Repeat | Repeat the effect multiple times. |
| Color Handler | Alternate color mode for Color version. |

</details>

---

[comment]: # (VV GS Denoiser)

<img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/thumbs/VV GS Denoise.jpg" alt="VV GS Denoiser" width="192" height="192" align="left" />
<img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/gifs/denoiser.gif" alt="Denoiser gif" width="192" height="192" align="right" />

### VV GS Denoiser
<br>
<div style="display:flex;flex-wrap:wrap;gap:24px;align-items:center;">
  <img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/tags/greyscale.png" alt="Greyscale" style="width:12.5%" />
  <div style="flex-basis:100%;height:0"></div>
  <img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/tags/sbsar.png"    alt="SBSAR"    style="width:12.5%" />
</div>
<br>
<details>
<summary><b>Description:</b></summary>
<hr>
<h3> Subtle denoiser for greyscale inputs.<br> Made for use with noise artifacted inputs or poorly quality ray-based bakes (AO; etc) </h3>
<hr>

| Parameter | Description |
| --- | --- |
| Mode Selector | How strong to denoise / which strength mode to use. |

</details>

---

[comment]: # (VV GFlipper)

<img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/thumbs/VV GFlipper.jpg" alt="VV GFlipper" width="192" height="192" align="left" />
<img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/gifs/gflipper.gif" alt="Gflippery gif" width="192" height="192" align="right" />

### VV GFlipper
<br>
<div style="display:flex;flex-wrap:wrap;gap:24px;align-items:center;">
  <img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/tags/color.png"    alt="Color"    style="width:12.5%" />
  <div style="flex-basis:100%;height:0"></div>
  <img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/tags/sbs.png"      alt="SBS"      style="width:12.5%" />
  <img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/tags/sbsar.png"    alt="SBSAR"    style="width:12.5%" />
</div>
<br>
<details>
<summary><b>Description:</b></summary>
<hr>
<h3> Simple G channel inversion / "flip".  </h3>
<hr>

| Parameter | Description |
| --- | --- |
| Flip G Channel | Flip or disable flip. |

</details>

---

[comment]: # (VV Range Select)

<img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/thumbs/VV Range Select GS.jpg" alt="VV Range Select" width="192" height="192" align="left" />
<img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/gifs/rangeselect.gif" alt="range select gif" width="192" height="192" align="right" />

### VV Range Select
<br>
<div style="display:flex;flex-wrap:wrap;gap:24px;align-items:center;">
  <img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/tags/greyscale.png" alt="Greyscale" style="width:12.5%" />
  <div style="flex-basis:100%;height:0"></div>
  <img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/tags/sbs.png"      alt="SBS"      style="width:12.5%" />
  <img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/tags/sbsar.png"    alt="SBSAR"    style="width:12.5%" />
</div>
<br>
<details>
<summary><b>Description:</b></summary>
<hr>
<h3> Select a range of greyscale values by setting a lower and upper boundary.<br> Specifically *does not* change original values (like histo nodes), unless Falloff is used. </h3>
<hr>

| Parameter | Description |
| --- | --- |
| Lower Boundary | Anything *below* this value is discarded. |
| Upper Boundary | Anything *above* this value is discarded. |
| Falloff | Remap values from lower boundary to upper boundary, using a curve profile defined by Falloff End.|
| Falloff End | Specifies endpoint for Falloff procedure. 1 will fully remap. 0.5 will "fall into" the original values halfway through the distance. |
| Background Value | Value to use for discarded pixels. |
</details>

---

[comment]: # (VV Shape Plus)

<img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/thumbs/VV Shape_Plus.jpg" alt="VV Shape Plus" width="192" height="192" align="left" />
<img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/gifs/shapeplus.gif" alt="Shape plus gif" width="192" height="192" align="right" />

### VV Shape Plus
<br>
<div style="display:flex;flex-wrap:wrap;gap:24px;align-items:center;">
  <img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/tags/greyscale.png" alt="Greyscale" style="width:12.5%" />
  <div style="flex-basis:100%;height:0"></div>
  <img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/tags/sbs.png"      alt="SBS"      style="width:12.5%" />
  <img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/tags/sbsar.png"    alt="SBSAR"    style="width:12.5%" />
</div>
<br>
<details>
<summary><b>Description:</b></summary>
<hr>
<h3> Extension of the Shape node; with built in axial offset & greyscale inversion. </h3>
<hr>

| Parameter | Description |
| --- | --- |
| NOTE: | See original shape node for more detail. |
| Offset | 2D transformation for the shape. |
| Invert | Invert the greyscale values of the output. |

</details>

---

[comment]: # (VV TextFilter)

<img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/thumbs/VV TextFilter.jpg" alt="VV TextFilter" width="192" height="192" align="left" />
<img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/gifs/textfilter.gif" alt="Text filter gif" width="192" height="192" align="right" />

### VV TextFilter
<br>
<div style="display:flex;flex-wrap:wrap;gap:24px;align-items:center;">
  <img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/tags/greyscale.png" alt="Greyscale" style="width:12.5%" />
  <div style="flex-basis:100%;height:0"></div>
  <img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/tags/sbs.png"      alt="SBS"      style="width:12.5%" />
  <img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/tags/sbsar.png"    alt="SBSAR"    style="width:12.5%" />
</div>
<br>
<details>
<summary><b>Description:</b></summary>
<hr>
<h3> Filter for mild degradation, blurring and alteration of text; without losing too much detail / original glyph shapes. <br> Good for wear / aging. </h3>
<hr>

| Parameter | Description |
| --- | --- |
| Relief Blur | Mild blur effect. |
| Pillowing | Softens hard angles and creates a pillowing effect overall.  |
| Smoothing | Smoothing applied to the entire input / image. Higher values soften the overall result |
| Clip Tweak | Slider value for threshold tweak. If output is "jagged" or looks funky; tweak this. |
| Repeat | Repeat the effect multiple times. |
| Chisel Normal | Slight of intermediate normal gradients for harder, more chiseled look. |
| Intensity | Normal intensity. |
| Normal Format | Flip G channel for oGL / dX. |

</details>

---

[comment]: # (VV Transform2D)

<img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/thumbs/VV Transform 2D Color.jpg" alt="VV Transform2D" width="192" height="192" align="left" />
<img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/gifs/transform2d.gif" alt="2D transform gif" width="192" height="192" align="right" />

### VV Transform2D
<br>
<div style="display:flex;flex-wrap:wrap;gap:24px;align-items:center;">
  <img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/tags/color.png"    alt="Color"    style="width:12.5%" />
  <img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/tags/greyscale.png" alt="Greyscale" style="width:12.5%" />
  <div style="flex-basis:100%;height:0"></div>
  <img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/tags/sbs.png"      alt="SBS"      style="width:12.5%" />
  <img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/tags/sbsar.png"    alt="SBSAR"    style="width:12.5%" />
</div>
<br>
<details>
<summary><b>Description:</b></summary>
<hr>
<h3> Exposed parameteric version of Transform2D node. <br> Mainly to bring similar functionality to Painter / nested params in Designer. </h3>
<hr>

| Parameter | Description |
| --- | --- |
| NOTE: | See node on-hover desc. or see [Transform2D docs](https://helpx.adobe.com/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/transformation-2d.html)|

</details>

---

[comment]: # (VV UCB)

<img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/thumbs/VV UCB.jpg" alt="VV UCB" width="192" height="192" align="left" />
<img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/gifs/ucb.gif" alt="UCB gif" width="192" height="192" align="right" />

### VV UCB
<br>
<div style="display:flex;flex-wrap:wrap;gap:24px;align-items:center;">
  <img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/tags/color.png"    alt="Color"    style="width:12.5%" />
  <div style="flex-basis:100%;height:0"></div>
  <img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/tags/sbs.png"      alt="SBS"      style="width:12.5%" />
  <img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/tags/sbsar.png"    alt="SBSAR"    style="width:12.5%" />
</div>
<br>
<details>
<summary><b>Description:</b></summary>
<hr>
<h3> Simple greyscale-to-color conversion using optimized Uniform Color node. Uses mask as alpha. <br> Optional background color. </h3>
<hr>

| Parameter | Description |
| --- | --- |
| FG Color | Foreground color. Color used by the mask input. |
| Enable BG Color | Enable background color. Overrides alpha. |
| BG Color | Background color. Rendered under the initial mask. |

</details>

---

[comment]: # (VV UV Border Distance)

<img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/thumbs/VV UV Border Distance.jpg" alt="VV UV Border Distance" width="192" height="192" align="left" />
<img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/gifs/borderdistance.gif" alt="borderdistance gif" width="192" height="192" align="right" />

### VV UV Border Distance
<br>
<div style="display:flex;flex-wrap:wrap;gap:24px;align-items:center;">
  <img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/tags/greyscale.png" alt="Greyscale" style="width:12.5%" />
  <div style="flex-basis:100%;height:0"></div>
  <img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/tags/sbs.png"      alt="SBS"      style="width:12.5%" />
  <img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/tags/sbsar.png"    alt="SBSAR"    style="width:12.5%" />
</div>
<br>
<details>
<summary><b>Description:</b></summary>
<hr>
<h3> More advanced; arguably strictly better interpretation of UV Border Distance node. <br> Allows for single pixel, exactly at border strokes. <br> Inline distance controls.<br> Very good for UV based bevels / borders. </h3>
<hr>

| Parameter | Description |
| --- | --- |
| Border Width | Width of border stroke |
| Border Offset | Offset the border stroke from the input's edge. |
| Blur/Blur Mode | Choose between none / Blur / Distance |
| Maximum Distance (or Blur Intensity) | Strength of effect |
| Distance Mode | Distance calcuation mode. Keep at Euclidean if not sure. |
| Levels On/Off | Switch for Levels settings. |
| Post Effects/UV Blur Intensity | Optional 2D blur strength occuring after other blurring / distance. |
| Post Effects/Contrast | Contrast occuring at the end of the process chain. |
| Post Effects/Invert | Invert final output |
| Limit Boundary | Limit rendering region to inside the bounds of the initial generated border. |

</details>

---

[comment]: # (VV UV Coord)

<img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/thumbs/VV UV Co-ords.jpg" alt="VV UV Coord" width="192" height="192" align="left" />
<img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/gifs/uv.gif" alt="uv gif" width="192" height="192" align="right" />

### VV UV Coord
<br>
<div style="display:flex;flex-wrap:wrap;gap:24px;align-items:center;">
  <img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/tags/color.png"    alt="Color"    style="width:12.5%" />
  <div style="flex-basis:100%;height:0"></div>
  <img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/tags/sbs.png"      alt="SBS"      style="width:12.5%" />
  <img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/tags/sbsar.png"    alt="SBSAR"    style="width:12.5%" />
</div>
<br>
<details>
<summary><b>Description:</b></summary>
<hr>
<h3> Simple UV coordinate input for UV Mapper nodes; etc.<br> Good for using with Warp nodes / other processing for interesting effects. </h3>
<hr>

| Parameter | Description |
| --- | --- |
| Standard | Rendering standard. Controls flip of UV coordinates for rendering order. If you're using a UV mapper node, or similar and things are upsidedown; switch this. <br> [Explanation:](https://alek-tron.com/TextureOrigins/TextureOrigins.html) |

</details>

---

[comment]: # (VV WaterScene)

<img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/thumbs/VV Water Scene.jpg" alt="VV WaterScene" width="192" height="192" align="left" />
<img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/gifs/water.gif" alt="water gif" width="192" height="192" align="right" />

### VV WaterScene
<br>
<div style="display:flex;flex-wrap:wrap;gap:24px;align-items:center;">
  <img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/tags/color.png"    alt="Color"    style="width:12.5%" />
  <div style="flex-basis:100%;height:0"></div>
  <img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/tags/sbs.png"      alt="SBS"      style="width:12.5%" />
  <img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/tags/sbsar.png"    alt="SBSAR"    style="width:12.5%" />
</div>
<br>
<details>
<summary><b>Description:</b></summary>
<hr>
<h3> Example of animation and pixel art inside Substance Designer. </h3>
<hr>

| Parameter | Description |
| --- | --- |
| Frame | Frame "timeline" slider. |
| Pink Coral/Thickness | Overall pink coral thickness. |
| Pink Coral/Random Thickness | Random per-strand thickness. |
| Green Coral/Tiling | Green coral tile factor.|
| Green Coral/Profile Slice | Curve profile options for coral |
| Green Coral/Hue | Hueshift. |

</details>

---
