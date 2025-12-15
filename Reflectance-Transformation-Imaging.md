In electron microscopy, there is a technique called electron backscatter diffraction. The basic idea is this: we fire a beam of electrons at a crystalline sample, and a small fraction of them scatter back after penetrating the surface. Because electrons behave not only as particles but also as waves, they are capable of typical wave phenomena such as diffraction and interference. Similar to X-ray diffraction, we get a diffraction patten, the so-called the so-called Kikuchi lines lines. The orientation of the crystal lattice can be obtained from this pattern. If we do that for every point on the surface, you can draw a map of the microstructure, with colors indicating the crystals orientation.

<p align="center"><img  src="https://upload.wikimedia.org/wikipedia/commons/6/6c/EBSD_orientation_map_of_ferrous_lath_martensite.jpg" width=300 align="center"></p>
<p align="center"><i>Example of a crystal orientation map, for a steel surface. Source: Tiberio, CC BY-SA 4.0 <https://creativecommons.org/licenses/by-sa/4.0>, via Wikimedia Commons</i></p>

I really like the idea of mapping crystals orientation that way. It's a bit like having a complementary political worldmap to a topographic map. 
But let's put scanning electron microscopy aside for now, and focus on the orientation mapping aspect. What if we apply this concept on a  macroscopic scale? Instead of microscopic crystallites in a flat sample, we examine larger crystals, which are visible to the naked eye, clustered on a mineral specimen. And instead of the crystal lattice orientation, we consider the orientation of the crystal's faces. This consideration would only be meaningful, if these faces are well pronounced and grew naturally (idiomorphic crystals) and are therefore at least somewhat related to the inner structure.

<p align="center"><img  src="https://github.com/LukasMoer/The-Basalt-Column/blob/main/rti/idea2.png" width=400 align="center"></p>
<p align="center"><i>Idea: Making a map where the color indicates the direction in which the individual crystal faces are pointing</i></p>

Its not a new idea- such maps were introduced 1996 by Krishnamurthy and Levoy and are called "normal maps".

You may argue that the individual crystals are embedded randomly in the matrix, so the crystal faces are going to point in any directions. A map would be quite useless in this case. For that reason, i will stick to mineral specimen, which are covered densely with crystals, so that a prefered direction can be expected due to intergrowth and twinning. But not too densely covered, that the crystals cant grow to their desired shape anymore, as it would be the case in granite. 

For a long time, studying the shape and symmetry of crystals was one of the only ways to deduce statements about their microstructure. Only the discovery of X-ray diffraction (XRD) techniques in the 1910's allowed to finally examine how the atoms are really arranged in a crystal. Nevertheless much of the framework of modern crystallography, for example Bravais lattices, Space Groups or  Miller Indices, was already developed in the pre-XRD era!

<p align="center"><img  src="https://github.com/LukasMoer/The-Basalt-Column/blob/main/rti/kristallformen.png" width=500 align="center"></p>
<p align="center"><i>Shapes of epidote crystals. From a very fascinating work of crystal morphology from 1916: an atlas of mineral crystal shapes. Source: Goldschmidt, V. (1916). Atlas der Krystallformen: Tafeln. Band III. Carl Winters Universitätsbuchhandlung Heidelberg. https://archive.org/details/atlasderkrystalltaf03gold/page/n3/mode/2up </i></p>

Back then, the shape of crystals was usually surveyed with a goniometer, as seen below. You shine light on the crystal from a certain angle and measure in which angle you see a bright reflection through the little telescope. But that apparatus is only practical for single crystals. The drawback, of course, is that such instruments are useful only for single crystals, and the procedure is quite painstaking.

<p align="center"><img  src="https://upload.wikimedia.org/wikipedia/commons/4/4f/Britannica_Goniometer_Horizontal-Circle.png" width=340 align="center"></p>
<p align="center"><i>Gonimeter for measuring the orientation of crystal faces. Source: Encyclopedia Britannica (1911), 11th ed., Vol. 12, p. 234</i></p>

So the question becomes: How do we determine the orientations of individual idiomorphic crystals within a polycrystalline sample?

# Setup 
I recently saw a documentary on tv, of how archeologists mounted a camera on a tripod and took mutliple  photos of a weathered relief, shining light from different angles on it. The purpose is to make subtle details more visible. This method is called "Reflectance Transformation Imaging" (RTI). So far so good, but how do they tell from which angle they shined the light on? Easy! You just place a reflective sphere next to the object! In the photos, the position of the specular highlight on the sphere directly reveals the azimuth and elevation of the light source. So simple yet effective!

The heritage foundation which developed this method provides a comprehensive tutorial, as well as software to process the images. But for our purposes, i will use the program GIMP to pre-process the photos and python to extract and visualize the data.

 Its important that the background is black and that the crystals are very dark too. Epidote and Sphalerite are therefore very suitable candidates! Why is it important? Because we want a clear contrast between the specular highlights and the diffuse reflection of the crystal. White Albite crystals would be a very bad choice here for example. 


# Preparation in GIMP

After taking the photos, the next step is to prepare them in GIMP for processing. We begin by creating a separate set of images that contains only the reflective sphere used to indicate the direction of the light source.

To do this, we import all images from the directory using File/Open as Layers. We then use the crop tool to isolate the sphere, applying the same crop to all layers at once. The result is a stack of square images, each with a side length equal to the diameter of the sphere.
We want to save all these images at once, preferably with sequential filenames such as 1.png, 2.png, etc. For this, we use File/Export As and save the layers collectively as an .ORA file. These are like ZIP archives containing all layers as numbered PNG images. All we need to do is to unpack it into a subdirectory, which we shall name “spheres.”

Let's move on to the actual specimen images. Here, we make only modest adjustments: I just enhanced the contrast and made sure that the bright pixels in the image are actually the glints of the crystal faces and not bright regions of the matrix. We then use Image/Scale Image to reduce the resolution to a reasonable size. Since we are working with dozens of images, an unnecessarily high resolution would only increase the computational load without adding useful information. Finally, the layers are exported as .ORA files again.

# Processing in python

What we want as a result is a single image that shows all crystal faces at once, each with a different color indicating its orientation. The direction can be expressed in polar coordinates (azimuth and inclination) or by a normal vector with components (x,y,z).

In computer graphics, it is standard practice to work with the normal vector and encode its components as colors using the following convention:

x e[−1,+1] → R e [0,255]

y e[−1,+1] →  G e [0,255]

z e[0,−1] → B: e [128,255]

Here is what we do: We begin with a black canvas, i.e. an array with the same dimensions as the specimen images, but filled with zeros. For each photo, we first read the sphere image, for example ./spheres/001.png. From this image, we determine the direction of the light source and compute the corresponding color. Then we read the corresponding specimen image from ./specimen/001.png. We go through every pixel and check whether the value exceeds a certain threshold. If so, we color the pixel at the same position in the black canvas with the calculated color.

# Results

Here is the resulting image:

# References
Krishnamurthy, V., & Levoy, M. (1996). Fitting Smooth Surfaces to Dense Polygon Meshes. Stanford Computer Graphics Lab’s Archive of Technical Publications. http://www.graphics.stanford.edu/papers/surfacefitting/surf_fit.pdf



