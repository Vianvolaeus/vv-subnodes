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

# Nodes

<details>
<summary><b>Content Tags</b></summary>
<hr>
<table>
  <tr>
    <td valign="top"><img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/tags/color.png" alt="Color" width="192" /></td>
    <td valign="top"><strong>Color</strong><br>Used for and compatible with Color inputs.</td>
  </tr>
  <tr>
    <td valign="top"><img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/tags/greyscale.png" alt="Greyscale" width="192" /></td>
    <td valign="top"><strong>Greyscale</strong><br>Used for and compatible with Greyscale inputs.<br>In Painter; these are compatible with Masks. </td>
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

[comment]: # (################)
[comment]: # (VV 2-Pass Soften)
[comment]: # (################)

<img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources/readme-resources/thumbs/VV 2-Pass Soften.jpg" alt="2pass thumb" width="192" height="192" align="left" />


### VV 2-Pass Soften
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




</details>

---

[comment]: # (################)
[comment]: # (Item name)
[comment]: # (################)

<img src="{thumbnail URL - https://github.com/Vianvolaeus/vv-subnodes/blob/resources//readme-resources/thumbs/{thumbnail.jpg}" alt="{thumbnail}" width="128" height="128" align="left" />


### Item name

<p align="left">
  <img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources//readme-resources/tags/color.png"    alt="Color"    width="20%" />
  <img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources//readme-resources/tags/greyscale.png" alt="Greyscale" width="20%" />
  <img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources//readme-resources/tags/sbs.png"      alt="SBS"      width="20%" />
  <img src="https://github.com/Vianvolaeus/vv-subnodes/blob/resources//readme-resources/tags/sbsar.png"    alt="SBSAR"    width="20%" />
</p>

<details>
<summary><b>Description:</b></summary>
<hr><br><br>

<h3> Summary of node.<br>Any additional details. </h3>
<hr>
 
[comment]: # (Parameter description table - enter params, light description)

| Parameter | Description |
| --- | --- |
| Category | Transform matrix node |
| Parameters | translation, rotation, scale — add specifics here |
| Notes | Add custom notes or usage examples here |

</details>

---