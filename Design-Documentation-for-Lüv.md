## Overview

Lüv features two styles of icons:

* Monochrome icons for actions, buttons, sidebars, panels and contextual menus; and
* Colorful icons for folders, applications, categories and mime types. 

Monochrome icons are simple and user-friendly. These icons are highly simplified in nature for use at small sizes. Colorful icons are more literal, but they can also be metaphorical. These icons have more complex designs that allow users to instantly recognize the concept that the graphic is representing.

Be mindful of how icons are used in specific components in an interface, like the application toolbar, buttons, or dialog windows where icons will inevitably vary in their size and design.

Each icon is created using our design guidelines to depict in simple and minimal forms the universal concepts used commonly throughout a UI.

====

### Actions

These icons are used to represent common actions like delete, print, and save. The design of `action` icons is simple, modern and friendly. Each icon is reduced to its minimal form, with every idea edited to its essence.

#### Design principles

Shapes are thin and geometric. Symmetry and consistency of shapes give the icons a unique quality, while keeping them simple and functional.

Icons must fit within a squared area set by the _icon grid_. Icons should be pixel perfect, this means that all objects must be aligned to the _pixel grid_. You can enable the pixel grid by pressing `Shift+3` on Inkscape.

#### Size

`Action` icons are displayed at 16px, 22px and 24px. When creating icons it’s important to zoom-in for precision and also to make sure that _Snap to grid_ is set to *always* in the _Document Properties_.

Inkscape provides a preview mode where you can visualize the icon in 16px, 24px, 32px, 48px and 128px. To visualize 22px icons change the document size to 24px, edit the icon and change it back to 22px.

#### Icon grid

The icon grid has been developed to facilitate consistency and establish a clear set of rules for the positioning of graphic elements. To visualize the icon grid for `action` icons press `Shift+bar`.

#### Graphic area

Overall the graphic elements should fit within a 16x16 area in 22x22 and 24x24 icons and a 12x12 area in 16x16 icons, however, in cases where the graphic is wider it can use up to 22px or 24px for 22x22 and 24px icons or 12px for 16x16px icons. Graphic elements need to keep the proper aspect ratio of what they're representing. Icons at all times have to have the same height of 16px for 22x22 and 24x24 icons and 12px for 16x16 icons.

> When adding symbols to graphics such as "+", "-", etc. they should be placed at the bottom right corner of the bigger graphic and there must at least 2px of clearance between each element for 22x22 and 24x24 icons and 1px for 16x16 icons. The symbols should have a size of 6x6 for 22x22 and 24x24 icons and 5x5 for 16x16 icons.

#### Geometry

`Action` icons consist of squares, rectangles and in some cases circles. This small palette of universal and simple elements make it easier to systematize their placement on the icon grid.

#### Strokes

`Action` icons use 2px strokes for 22x22 and 24x24 icons with outlines and fill objects. Maintain a consistent stroke width in all instances, including curves, angles, and both interior and exterior strokes. `Action` icons at 16x16 use 1px strokes.

====

### Symbolic icons for GTK 3

Symbolic icons are the same as 16x16 icons and therefore follow the same rules for their design. These icons however use a specific color: `#bebebe` which allows these icons to change color depending on the GTK theme used. If this color is not used then *icons will not change their color*.

====

### Applications

Designing an icon for your application lets you showcase your app to users. In the desktop, an icon is the first introduction that users have to your app. The icon also appears on the application menu as a way for users to open your app.

App icons are an essential vehicle for communicating your software. Simple, bold, and friendly, they communicate the core idea and intent of a software.

#### Design approach

`Application` icon design is created by incorporating flat design and skeuomorphism. The basic design principle is that of consistency and it’s based on Android’s community motto: *Be together not the same*. Icons use a baseline and this will allow the icons to have different dimensions but still be consistent with each other.

Not everything is a square, a circle, a rectangle or in a particular shape. For instance Inkscape. Inkscape would’ve been replaced for something more generic instead the icon is based off the original logo and retains many of the features of the logo however it is consistent with the rest of the icons. In other cases like VLC change comes by re-imagining the application’s interface and keeping a particular trait of their branding: the orange color.

These icons use a _baseline_ and this allows them to have different dimensions but still be consistent with each other as their perspectives start from the same point. Icons are symmetric and pixel perfect and use borders to distinguish each element from the one below or above it and from the background of the application itself.

The _baseline_ is created from the bottom guide set by the graphic area; in 64x64 icons that is 5px from the bottom of the canvas to the top; in 48x48 icons that is 4px and in 32x32 icons that is 2px.

The icons are representative of real world and metaphorical conceptions of the software. Including elements that are linked to the software functionality like UI elements in the icons can make the icons recognizable to the users. There are instances however where it's best to simply adapt the original logo of the software to the style of the rest of the icons.

#### Size

`Application` icons are displayed at 256x256, 128x128, 64x64, 48x48, 32x32, 24x24, 22x22 and 16x16. When creating icons for all these different sizes *avoid down scaling the original graphic* that is not the correct way to create a new icon for each size, instead, make a new icon from the ground up and accommodate the features of the larger icon into the smaller icon. If you find that not all the detail of the larger icon fits remove those extra bits but make sure to retain the design of the larger icon.

#### Graphic area

The graphic area for `application` icons will vary from size to size and form icon to icon. Unlike `action` icons `application` icons don't have to fit inside the defined area but this area is to serve as boundaries to create the graphic.

* 64x64: Create a new document; set the document size to 64x64, use the rectangle tool to draw a 54x54 square and center it; convert the object to guides by pressing `Shift+G`.
* 48x48: Create a new document; set the document size to 48x48, use the rectangle tool to draw a 40x40 square and center it; convert the object to guides by pressing `Shift+G`.
* 32x32: Create a new document; set the document size to 32x32, use the rectangle tool to draw a 28x28 square and center it; convert the object to guides by pressing `Shift+G`.

#### Geometry

`Application` icons use squares and rectangles that have a radii of 3px, 2px, 1px and 0px or circles. Applying the correct radii is dependent on the size of the icon and how many elements are already layered in the canvas. For instance: In a 64x64 icon the *root element* will have corners with a radii of 3px and the element above it will have a radii of 2px. For 48x48 and 32x32 icons the *root element* has a radii of 2px and the element above will have a radii of 1px.

> The visual discrepancy that results in having both elements with the same radii is notable and causes the icon to lose consistency with the styling.

Height and width in rectangular icons can vary but the height doesn't have to exceed the *graphic area*. That means that for example: icons can't exceed 54px height but can have between 54 and 64px in width in 64x64 icons. 

The diameter of circular icons is **fixed**:

* 64x64: 52x52
* 48x48: 38x38
* 32x32: 26x26

#### Borders

`Application` icons use 1px borders to differentiate elements from each other and the application background. At all times the border must be 1px. The border is created by drawing a larger or bigger element and then a smaller element above it and not by using the border that Inkscape adds to the elements. The border color is darker than the element above it, using the [HSL color model](https://en.wikipedia.org/wiki/HSL_and_HSV) the border has a lower  _lightning_ value of -10 than the element above which is lighter.

#### Shadows

`Application` icons use **drop shadows** to accentuate their shape from the background of the application or the application launcher. The most prominent shadow is the shadow of the *root element*. The shadow of this element is divide in 3 objects but the size, the radii of its corners and the starting point of the gradient is different from size to size. The shadow of the *root element* is also determined by the shape of the icon, whether is a regular shape like a square, rectangle or a circle or an irregular shape like a rhombus.

*For regular shapes*:

* Squares/rectangles:

  * Draw a 3px radii square or rectangle of the same width and height of the *root element*; place your cursor at the bottom leftmost corner of the element and press `Shift+6` to use the *Bezier tool* and create a line that goes 3px from the left of the element to the right and 4px from the bottom to the top; place your cursor at the bottom rightmost corner of the element and press `Shift+6` to use the *Bezier tool* and create a line that goes 3px from the right of the element to the left and 4px from the bottom to the top; select each resulting element individually then press `G` and use the *Gradient* tool; drag the your cursor from the top the bottom to create a *linear gradient*  with the *first stop* (a square) at the top; select the *first stop* and color it `#000000` with 255 Alpha value; select the *last stop* and color it `#000000` with 0 Alpha value; select the leftmost element and apply a *radial gradient*; drag the *first stop* of the radial gradient to the same Y axis as the *linear gradient*; repeat for the rightmost element; 

    * *64x64*: Move the three elements 3px above the bottom edge of the canvas.
    * *48x48*: Move the three elements 2px above the bottom edge of the canvas.
    * *32x32*: Move the three elements to the bottom edge of the canvas.

* Circles:

  * Draw a circle of the same diameter of the *root element*; press `G` to use the *Gradient* tool and apply a *radial gradient*; create a new stop at the end of the gradient so that there's 3 stops; color the first stop of the *radial gradient* `#000000` with 255 Alpha value; drag the *middle stop* 2px before the final stop and color it `#000000` with 127 Alpha value; select the *last stop* and color it `#000000` with 0 Alpha value;

    * *64x64*: Move the element 3px above the bottom edge of the canvas.
    * *48x48*: Move the element 2px above the bottom edge of the canvas.
    * *32x32*: Move the element to the bottom edge of the canvas.

*For irregular shapes*:

  * After completing the design press `Ctrl++` to create a union of the paths that conform the icon; divide the resulting element(s) accordingly to create the shadow; use linear or radial gradients as appropriate with the necessary stops to create the same effect of drop shadow as the other icons.

    * *64x64*: Move the element 3px above the bottom edge of the canvas.
    * *48x48*: Move the element 2px above the bottom edge of the canvas.
    * *32x32*: Move the element to the bottom edge of the canvas.

It's important that even though the design of the icon features an irregular shape the shadow must be consistent.

====

### Categories

These icons are used in start menus like Kickoff, Cinnamon, XFCE, LXDE and Mate for the `categories` where installed software are sorted like: Education, Graphics, Multimedia, Utilities, etc.

#### Design approach

See [Applications](https://github.com/NitruxSA/luv-icon-theme/wiki/Design-Documentation-for-L%C3%BCv#design-approach).

#### Size

The icons are displayed at 32x32, 24x24, 22x22 and 16x16. When creating icons for all these different sizes *avoid down scaling the original graphic* that is not the correct way to create a new icon for each size, instead, make a new icon from the ground up and accommodate the features of the larger icon into the smaller icon. If you find that not all the detail of the larger icon fits remove those extra bits but make sure to retain the design of the larger icon.

#### Graphic area

The graphic area for `application` icons will vary from size to size and form icon to icon. Unlike `action` icons `application` icons don't have to fit inside the defined area but this area is to serve as boundaries to create the graphic.

* 32x32: Create a new document; set the document size to 32x32, use the rectangle tool to draw a 28x28 square and center it; convert the object to guides by pressing `Shift+G`.
* 24x24: Create a new document; set the document size to 24x24, use the rectangle tool to draw a 20x20 square and center it; convert the object to guides by pressing `Shift+G`.
* 22x22: Create a new document; set the document size to 22x22, use the rectangle tool to draw a 18x18 square and center it; convert the object to guides by pressing `Shift+G`.
* 16x16: Create a new document; set the document size to 16x16, use the rectangle tool to draw a 14x14 square and center it; convert the object to guides by pressing `Shift+G`.

#### Geometry

See [Applications](https://github.com/NitruxSA/luv-icon-theme/wiki/Design-Documentation-for-L%C3%BCv#geometry-1). For 32x32 icons the *root element* has a radii of 2px and the element above will have a radii of 1px. For 24x24, 22x22 and 16x16 icons the *root element* has a radii of 1px and the element above will have a radii of 0px.

The diameter of circular icons is **fixed**:

* 32x32: 26x26
* 24x24: 18x18
* 22x22: 16x16
* 16x16: 14x14

#### Borders

See [Applications](https://github.com/NitruxSA/luv-icon-theme/wiki/Design-Documentation-for-L%C3%BCv#borders).

#### Shadows

See [Applications](https://github.com/NitruxSA/luv-icon-theme/wiki/Design-Documentation-for-L%C3%BCv#shadows).

*For regular shapes*:

* Squares/rectangles:

  * Draw a 3px radii square or rectangle of the same width and height of the *root element*; place your cursor at the bottom leftmost corner of the element and press `Shift+6` to use the *Bezier tool* and create a line that goes 3px from the left of the element to the right and 4px from the bottom to the top; place your cursor at the bottom rightmost corner of the element and press `Shift+6` to use the *Bezier tool* and create a line that goes 3px from the right of the element to the left and 4px from the bottom to the top; select each resulting element individually then press `G` and use the *Gradient* tool; drag the your cursor from the top the bottom to create a *linear gradient*  with the *first stop* (a square) at the top; select the *first stop* and color it `#000000` with 255 Alpha value; select the *last stop* and color it `#000000` with 0 Alpha value; select the leftmost element and apply a *radial gradient*; drag the *first stop* of the radial gradient to the same Y axis as the *linear gradient*; repeat for the rightmost element;

    * *32x32*: Move the three elements to the bottom edge of the canvas.

  * Draw a 1px radii square or rectangle of the same width and height of the *root element*; place your cursor at the bottom leftmost corner of the element and press `Shift+6` to use the *Bezier tool* and create a line that goes 3px from the left of the element to the right and 3px from the bottom to the top; place your cursor at the bottom rightmost corner of the element and press `Shift+6` to use the *Bezier tool* and create a line that goes 3px from the right of the element to the left and 3px from the bottom to the top; select each resulting element individually then press `G` and use the *Gradient* tool; drag the your cursor from the top the bottom to create a *linear gradient*  with the *first stop* (a square) at the top; select the *first stop* and color it `#000000` with 255 Alpha value; select the *last stop* and color it `#000000` with 0 Alpha value; select the leftmost element and apply a *radial gradient*; drag the *first stop* of the radial gradient to the same Y axis as the *linear gradient*; repeat for the rightmost element;

    * *24x24*: Move the three elements to the bottom edge of the canvas.
    * *22x22*: Move the three elements to the bottom edge of the canvas.
    * *16x16*: Move the three elements to the bottom edge of the canvas.

* Circles:

  * See [Applications](https://github.com/NitruxSA/luv-icon-theme/wiki/Design-Documentation-for-L%C3%BCv#shadows).

    * *32x32*: Move the three elements to the bottom edge of the canvas.
    * *24x24*: Move the three elements to the bottom edge of the canvas.
    * *22x22*: Move the three elements to the bottom edge of the canvas.
    * *16x16*: Move the three elements to the bottom edge of the canvas.

*For irregular shapes*:

  * After completing the design press `Ctrl++` to create a union of the paths that conform the icon; divide the resulting element(s) accordingly to create the shadow; use linear or radial gradients as appropriate with the necessary stops to create the same effect of drop shadow as the other icons.

    * *32x32*: Move the three elements to the bottom edge of the canvas.
    * *24x24*: Move the three elements to the bottom edge of the canvas.
    * *22x22*: Move the three elements to the bottom edge of the canvas.
    * *16x16*: Move the three elements to the bottom edge of the canvas.

It's important that even though the design of the icon features an irregular shape the shadow must be consistent.

====

### Devices

These icons are occacsionally used by desktop environments in notifications or in some applications like Gnome Disks, Partition Manager, the Unity launcher, Plasma 5 System Settings, various file managers side panels and are used to display devices like hard drives, optical drives, CPU, RAM, input peripherals, etc.

#### Design approach

For 48x48 and 32x32 see [Applications](https://github.com/NitruxSA/luv-icon-theme/wiki/Design-Documentation-for-L%C3%BCv#design-approach).

For 16x16 see [Actions](https://github.com/NitruxSA/luv-icon-theme/wiki/Design-Documentation-for-L%C3%BCv#actions).

#### Size

The icons are displayed at 48x48, 32x32 and 16x16. When creating icons for all these different sizes *avoid down scaling the original graphic* that is not the correct way to create a new icon for each size, instead, make a new icon from the ground up and accommodate the features of the larger icon into the smaller icon. If you find that not all the detail of the larger icon fits remove those extra bits but make sure to retain the design of the larger icon.

#### Graphic area

For 48x48 and 32x32 see [Applications](https://github.com/NitruxSA/luv-icon-theme/wiki/Design-Documentation-for-L%C3%BCv#graphic-area).

For 16x16 see [Actions](https://github.com/NitruxSA/luv-icon-theme/wiki/Design-Documentation-for-L%C3%BCv#actions).

#### Geometry

For 48x48 and 32x32 see [Applications](https://github.com/NitruxSA/luv-icon-theme/wiki/Design-Documentation-for-L%C3%BCv#geometry-1).

For 16x16 see [Actions](https://github.com/NitruxSA/luv-icon-theme/wiki/Design-Documentation-for-L%C3%BCv#actions).

#### Borders

For 48x48 and 32x32 see [Applications](https://github.com/NitruxSA/luv-icon-theme/wiki/Design-Documentation-for-L%C3%BCv#borders).

#### Shadows

For 48x48 and 32x32 see [Applications](https://github.com/NitruxSA/luv-icon-theme/wiki/Design-Documentation-for-L%C3%BCv#shadows).

It's important that even though the design of the icon features an irregular shape the shadow must be consistent.

====

### Emblems
### Emotes
### Mime Types
### Places
### Status

====

### Color Palettes

Lüv uses the [Material Design Color Palette from Google](https://www.google.com/design/spec/style/color.html#color-color-palette). The icons are created using Inkscape but Inkscape doesn't come with the appropriate color palette however you can download it from [this repository](https://github.com/drac/Material-Design-Color-Palette-for-Inkscape).

*The following is a recollection of tools and concepts to help non-designers create icons that are consistent with the style rules of this icon theme. It's important to understand these concepts.*

In the visual arts, color theory is a body of practical guidance to color mixing and the visual effects of a specific color combination. There are also definitions (or categories) of colors based on the color wheel: primary color, secondary color and tertiary color.

##### Primary, Secondary, and Tertiary Colors

*Primary colors* are red, yellow, and blue. -- these are colors that cannot be created by combining two other colors.

*Secondary colors*, on the other hand, are the three (green, purple, orange) colors that are formed by combining the primary colors. 

*Tertiary colors* are created when you mix a primary color with secondary color. 

![Color Theory 101: How to Choose the Right Colors for Your Designs
Written by Bethany Cartwright | @bhopecart](http://cdn2.hubspot.net/hubfs/53/123b.png?t=1463782287132)

*Hue*: Hue is pretty much synonymous to what we actually mean when we said the word “color.” All of the primary and secondary colors, for instance, are “hues.”

*Shade*: You may recognize the term “shade” because it’s used quite often to refer to light and dark versions of the same hue. But actually, a shade is technically the color that you get when you add black to any given hue. The various “shades” just refer to how much black you’re adding.

*Tint*: A tint is the opposite of a shade, but people don't often distinguish between a color’s shade and a color’s tint. You get a different tint when you add white to a color. So, a color can have a range of both shades and tints.

*Tone (or Saturation)*: You can also add both white and black to a color to create a tone. Tone and saturation essentially mean the same thing, but most people will use saturation if they're talking about colors being created for digital images. Tone will be used more often for painting.

![Color Theory 101: How to Choose the Right Colors for Your Designs
Written by Bethany Cartwright | @bhopecart](http://cdn2.hubspot.net/hub/53/hubfs/00-Blog-Related_Images/types_of_colors.png?t=1463782287132&width=450&height=342)

*RGB* stands for Red, Green, Blue, and is based on the additive color model of light waves. RGB color models are designed for electronic displays, including computers.

For computers, RGB is created using scales from 0 to 255. So, black would be R=0, G=0, and B=0. White would be R=255, G=255, and B=255.

![Color Theory 101: How to Choose the Right Colors for Your Designs
Written by Bethany Cartwright | @bhopecart](http://cdn2.hubspot.net/hub/53/hubfs/rgb-1.png?t=1463782287132&width=320&height=304)

*The analog colors* are those colors which lie on either side of any given color. Often these are color schemes found in nature.

![](http://www.colorsontheweb.com/images/analogous.gif)

*The complementary colors* are the colors which are directly opposite from one another on the color wheel. Complementary colors are contrasting and stand out against each other. 

![](http://www.colorsontheweb.com/images/complementary.gif)

*Split complementary* is a color and the analogous colors to its complement color. Using split complementary colors can give you a design with a high degree of contrast, yet still not as extreme as a real complementary color.

![](http://www.colorsontheweb.com/images/split.gif)

*Triad colors* are three hues equidistant on the color wheel.

![](http://www.colorsontheweb.com/images/triad.gif)

##### Tools

1. [Adobe Color CC](https://color.adobe.com/es/create/color-wheel/)

2. [Coolors](https://coolors.co/)

3. [Paletton](http://paletton.com/)

4. [Color Schemer Online v2](http://www.colorschemer.com/online.html)


##### References

1. [Color theory, Wikipedia](https://en.wikipedia.org/wiki/Color_theory)

2. [Color Theory 101: How to Choose the Right Colors for Your Designs](http://blog.hubspot.com/marketing/color-theory-design#sm.0000zmwqgnjkednmv622rjnvk705k)

3. [Colors on the Web](http://www.colorsontheweb.com/i)

====

### Pixel Perfect

Pixel Perfect means that graphics are not blurry. It means that every element and object is aligned to the pixel grid in Inkscape. It means sharp and clear icons for the user desktop. Icons are all about clarity and communication. Blurry icons can’t communicate as good as sharp ones. Simple as that

##### Dimensions

Width and height should be even numbers. It could be of any standard size: 16×16; 22×22; 32×32; 48×48; 64×64 128×128, etc.

##### Units

Pixels. That’s why it’s called pixel perfect, not millimeters perfect

##### Align New Objects to Pixel Grid
Ok, this one is very important. Go and check this feature. Press `Ctrl+Shift+D` and go to Snap and check *Snap to grids* is set to *Always snap*.

*Use whole object measurements*. This is the key to creating pixel perfect icons. Make sure all the dimensions, object sizes, positioning coordinates, stroke width, etc. are whole numbers. Every single measurement. Avoid any free-hand drawing for regular shapes. Instead, choose an object tool (ellipse, rectangle, etc.) and click on the screen.

*All numbers should be even*. When working on your icons, try to keep your object height and width measurements in even numbers (2, 4, 6, 8, 10, 12, etc..).


##### References

1. [PIXEL PERFECT PRECISION HANDBOOK 3](https://ustwo.com/blog/the-ustwo-pixel-perfect-precision-handbook-3/)

2. [How to Master Pixel Perfect Icons](http://iconutopia.com/how-to-design-pixel-perfect-icons/)


