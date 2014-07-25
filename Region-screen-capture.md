By default quick crop setting is enabled, this setting will capture selected region as soon as mouse left button is released. To be able to move/resize or create multiple regions you must disable this setting from here:

![](http://i.imgur.com/KnobGV3.png)

Following instructions will presume quick crop setting is disabled.

### Instructions

* After creating region(s) `double click` anywhere or press `Enter` to capture these region(s)
* You can `right click` on region to remove it
* `Space` key captures full screen
* `Right click` empty area or press `Esc` to cancel capture

### When region is not selected or when drawing region

* `Arrow keys` will move cursor position
* Holding `Ctrl` will increase cursor move step to 5 pixel instead 1 pixel

### When drawing region

* Holding `Shift` will use proportional resizing (Width and height will be same size like square or circle)

### When region is selected

* `Arrow keys` will move left top position for resize region
* `Tab` key will swap this anchor position to right bottom
* Holding `Shift` will move the entire region instead of resizing
* Holding `Ctrl` will increase resize/move step to 5 pixel instead 1 pixel

### Other hotkeys

* Use `mouse wheel` to change magnifier pixel count
* If you hold `Ctrl` while using `mouse wheel` then magnifier pixel size will change instead pixel count
* When using Rounded Rectangle region pressing `+ or - (Numpad)` will change corner radius
* When using Triangle region pressing `+ or - (Numpad)` will change triangle angle
* `Q` key toggles quick crop
* `I` key toggles coordinate and size information visibility
* `M` key toggles magnifier visibility
* `C` key toggles screen wide crosshair visibility
* `Ctrl + C` copies position and size info of selected region to clipboard

### What is difference of rectangle captures in capture menu?

* `Rectangle (Objects)` is same as `Rectangle` capture but also allow you to hover on windows or controls and be able to capture region of them without require to drag rectangle area. Example when you move cursor to top of button in one window it will show as region and you can click on it to capture button area. But in some windows control regions not obtainable but still be able to quickly capture window areas can be handy.

* `Rectangle (Light)` is designed to be fast as possible for slow computers but still peoples can prefer it even with fast computers too because it is more simple.

* `Rectangle (Annotate)` is using `Rectangle (Light)` as base and allows to draw on screen with pencil. Pressing `Ctrl` key will enable drawing mode.