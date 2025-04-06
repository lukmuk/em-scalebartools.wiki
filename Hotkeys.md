The following hotkeys are enabled when EMScaleBarTools is selected as a toolset:


#### [ p ] - Save image as `png`.

#### [ s ] - Save image as `svg`. Requires [BioVoxxel Figure Tools](https://github.com/biovoxxel/BioVoxxel-Figure-Tools).

#### [ j ] - Save image as `jpeg`. Prompts for quality/compression factor. Please do **not** use `jpeg` in publications.

#### [ c ] - Copy image to system clipboard.  
Will automatically re-scale small images without interpolation (=nearest neighbor interpolation) if "Auto re-scale images" option is enabled in the QuickScaleBar options.

Example: Copying a small 16x8 image from Fiji without and with the "Auto re-scale images" option enabled.  
Notice how PowerPoint automatically interpolates the 16x8 image without the re-scaling option.
<img title="Basic usage" src="https://github.com/lukmuk/em-scalebartools/blob/main/images/hotkeys_c_autorescale.gif" alt="Basic usage" data-align="left" width="800">

#### [ t ] - Switch scale bar and label positions.  
Note: The non-default switched position (label above scale bar) requires additional processing steps and is slower than the default position (scale bar above label).  
It is faster to use the default position for choosing the size/position/length and only switch the scale bar/label in the final step.

<img title="Basic usage" src="https://github.com/lukmuk/em-scalebartools/blob/main/images/hotkeys_t.gif" alt="Basic usage" data-align="left" width="450">

## Numpad/Laptop hotkeys
The numpad gives quick control over the scale-bar appearance. For users without a numpad (i.e., most Laptops), alternative hotkeys are set upon loading EMScaleBarTools.

#### [*] - Open QuickScaleBar Options menu

#### [5] / Laptop version: [5] on number row  - Add/remove scale bar. With ALT key pressed: Switch black/white color.  
<img title="Basic usage" src="https://github.com/lukmuk/em-scalebartools/blob/main/images/hotkeys_5.gif" alt="Basic usage" data-align="left" width="450">

ALT mode will also switch background colors if present:  
<img title="Basic usage" src="https://github.com/lukmuk/em-scalebartools/blob/main/images/hotkeys_5_bg.gif" alt="Basic usage" data-align="left" width="450">

#### [4], [6] / Laptop version: [1], [2] on number row - De-/Increase scale-bar length in 1-2-5 series. With ALT key pressed: Specify a custom scale-bar length in measurement units.
The upper limit is given by the image width. The lower limit is given by length = 1 unit.

<img title="Basic usage" src="https://github.com/lukmuk/em-scalebartools/blob/main/images/hotkeys_4-6.gif" alt="Basic usage" data-align="left" width="450">  

#### [2], [8] / Laptop version: [3], [4] on number row - De-/Increase scale-bar size via scaling factor. With ALT key pressed: Specify the scaling factor.  

<img title="Basic usage" src="https://github.com/lukmuk/em-scalebartools/blob/main/images/hotkeys_2-8.gif" alt="Basic usage" data-align="left" width="450">  

#### [1], [3], [7], [9] / Laptop version: [6] on number row (toggle between positions)  - Move scale bar to [1] lower left, [3] lower right, [7] upper left, [9] upper right (i.e., the four corners of the numpad).

<img title="Basic usage" src="https://github.com/lukmuk/em-scalebartools/blob/main/images/hotkeys_1-3-7-9.gif" alt="Basic usage" data-align="left" width="450">  

#### [0] / Laptop version: [7] on number row  - Reset scale bar. Reset to lower right corner. Set scaling factor to 1.

<img title="Basic usage" src="https://github.com/lukmuk/em-scalebartools/blob/main/images/hotkeys_0.gif" alt="Basic usage" data-align="left" width="450">  

