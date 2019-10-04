Welcome to the ToolPath wiki!

We have art projects! We want to use images, fancy fonts, and found art to make: 
* plywood cutouts on the 4'x4' CNC router
* sheet metal cutouts on the 4'x4' plasma torch
* stencils and lithophanes on a 3D printer 

So... first we need to convert bitmap images into vector format files. 

[Wikipedia - Image Tracing](https://en.wikipedia.org/wiki/Image_tracing) describes what that means.

There are many ways to do this:

* The free program [Inkscape](https://inkscape.org/about/overview/) has a tool called 'Potrace'

* [Adobe Illustrator](https://www.adobe.com/products/illustrator.html) 

* Free web-based 'vectorization' converters

Anna has provided 2 bitmap images that we can use to figure out workflows for making the 'toolpath' files that the machines use to cut out or print the objects.

![](https://github.com/galejohn/ToolPath/blob/master/IMG_7136.JPG)

![](https://github.com/galejohn/ToolPath/blob/master/IMG_7137.jpeg)

First, let's try one of the free web-based vectorization tools:
[Autotracer.org](https://www.autotracer.org/)

![](https://github.com/galejohn/ToolPath/blob/master/IMG_7136.svg)

![](https://github.com/galejohn/ToolPath/blob/master/IMG_7137.svg)

Because the original bitmap images have shades of grey, they are going to need some pre-processing so that the vectorization will be able to make clean silhouettes. We need to convert them so that each pixel is either pure black or pure white. 














