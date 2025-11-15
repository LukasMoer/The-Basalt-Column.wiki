I have always been enchanted by old mineral illustrations, such as those by R. Brauns from 1903. The meticulous details and charmfully stylized realism of these artworks have always inspired me. I have long wished to master the skill of painting in such a realistic yet artistic way. Then I figured: why not write a Python program that could help me out with some kind of "painting by numbers" to draw them?
<p align="center">
<img  src="https://github.com/LukasMoer/The-Basalt-Column/blob/main/illustration/dioptas.png" width=250 align="center"></p>
<p align="center"><i>Dioptase Illustration. Source: Brauns, Reinhard. (1903). Das Mineralienreich. Fritz Lehmann Verlag, Stuttgart.</i></p>

## The approach

The idea is quite straightforward: take a photo, look at each pixel's color, compare it to a predefined palette, and replace it with the best matching color. To create my color palette, I used ordinary colorpencils and drew a range of color samples on a sheet of paper. To extend the available color range, I shaded each color using pencils of different hardness. The result was a diverse palette of colors:

<p align="center">
<img  src="https://github.com/LukasMoer/The-Basalt-Column/blob/main/illustration/palette.jpg" width=600 align="center"></p>
<p align="center"><i>Palette of available colors, made by blending colored pencils with graphite pencils</i></p>

Using the image processing software GIMP, I extracted the RGB values from each color of my palette and stored them in a separate text file. With the palette ready, the next step was to write the actual program.

## Understanding colorspaces
But before diving into coding, we need to think about how to quantify how well a color matches. For that, it's essential to understand the concept of colorspaces: Every color can be represented as a combination of red, green, and blue components, each with varying intensity; By a set of three numbers.

This concept is analogous to a three-dimensional coordinate system where colors exist in an RGB color space. The same way a position in real space can be described by three coordinates (x, y, z), we can think of a color as a point in the "colorpsace" with the coordinates (R, G, B) values. In the figure below, the colors of my pencil palette are represented as individual points in this color space

<p align="center">
<img  src="https://github.com/LukasMoer/The-Basalt-Column/blob/main/illustration/d9123236-c9af-41d8-87b9-48d0b5a065cf.png" width=600 align="center"></p>
<p align="center"><i>Each color of the palette plotted as a point in the colorspace</i></p>

Mathematically, colorspaces and physical spaces share the same underlying concept—both are vector spaces. In these spaces, vectors can be defined, and distances between points can be computed using well-known formulas. This realization is powerful because it provides a way to quantify the similarity or difference between two colors numerically. We can define vectors, and compute the distance between two points in the same way we can do in the position space. Great! This distance between points in colorspace is exactly what we need to quantify the similarity between two colors and find the best match!

## Outlining the program steps

Now that we understand how to compare colors mathematically, we can outline the steps the program needs to follow:</p> <!-- /wp:paragraph --> <!-- wp:list {"ordered":true} --> <ol class="wp-block-list"><!-- wp:list-item --> <li><em>Read the image to be processed and the list of available colors from the palette.</em></li> <!-- /wp:list-item --> <!-- wp:list-item --> <li><em>For each pixel in the image....</em><!-- wp:list --> <ul class="wp-block-list"><!-- wp:list-item --> <li><em> ..compute the distance between the pixel's color and each available color in the palette.</em></li> <!-- /wp:list-item --> <!-- wp:list-item --> <li><em>…and replace the pixel with the best matching color.</em></li> <!-- /wp:list-item --></ul> <!-- /wp:list --></li> <!-- /wp:list-item --> <!-- wp:list-item --> <li><em>Display the final processed image.</em></li> <!-- /wp:list-item --></ol> <!-- /wp:list --> <!-- wp:paragraph --> <p>My python code to implement these steps can be found in my <a href="https://github.com/LukasMoer/illustrating"><mark style="background-color:rgba(0, 0, 0, 0)" class="has-inline-color has-accent-3-color">repository</mark></a>.</p> 

This is what the output would look like, by an example of a beautiful Dioptase specimen from Tsuneb, Namibia:

<p align="center">
<img  src="https://github.com/LukasMoer/The-Basalt-Column/blob/main/illustration/vorhernacher.png" width=550 align="center"></p>
<p align="center"><i>Photo of a dioptase specimen (left) and the output of the program (right).</i></p>


For displaying the processed image, i used a little trick to make the process of drawing easier for me.</p> <!-- /wp:paragraph --> <!-- wp:paragraph --> <p>I have a total of 384 available colors, but the majority of these are merely variations created by shading the 46 base colored pencils with graphite pencils of different hardness levels. It is way more efficient to first apply the fully saturated colors and then add a second layer using graphite pencils to achieve shading and tonal variations- rather than applying each tonal variation as an individual color

<p align="center">
<img  src="https://github.com/LukasMoer/The-Basalt-Column/blob/main/illustration/splitup.png" width=550 align="center"></p>
<p align="center"><i>Decomposition of the output image into a pure color channel and a pencil channel to draw more efficiently</i></p>



These images can be turned into contours, as we know them from paint-by-the-numbers sets, by applying a Laplacian operator to the image. When I fetched my colored pencils and started to bring these overly saturated colors on to the paper, it just felt utterly counterintuitive and incorrect! Yet, to my amazement, the magic happened when i applied the shading and this shrill mess gradually transformed into my very first mineral illustration:

<p align="center">
<img  src="https://github.com/LukasMoer/The-Basalt-Column/blob/main/illustration/f14d2190-0612-40db-ae31-d4557575cd57%20(1).png" width=480 align="center"></p>
<p align="center"><i>My very first result</i></p>


And others examples with Rhodochrosite and Pyrite:
<p align="center">
<img  src="https://github.com/LukasMoer/The-Basalt-Column/blob/main/illustration/47afbd16-3737-453b-957c-10cefe03d503.png" width=480 ><img  src="https://github.com/LukasMoer/The-Basalt-Column/blob/main/illustration/e0f696ad-b958-4bec-a92c-c6deaad19f15.png" width=440 align="center"></p>
<p align="center"><i>Drawingsof Rhodocrosite and Pyrite</i></p>

## Migraine-artifacts and other curious findings

In a figure above, the color palette was plotted as points within the RGB colorspace. It is safe to say that it is difficult to recognize any meaningful pattern in this point cloud. This is a common problem when projecting a 3D structure onto 3D. But sometimes, when viewed from the right angle, underlying structures and relationships may become apparent. One of the most powerful tools in data analysis for uncovering optimal perspectives is Principal Component Analysis (PCA). PCA helps us extract the most valuable insights from a 2D projection of 3D or even higher-dimensional data. By viewing the data from angles that reveal the most significant trends, we can better interpret and analyze patterns within the scattered points, that might otherwise be obscured. Let’s give it a try!

<p align="center">
<img  src="https://github.com/LukasMoer/The-Basalt-Column/blob/main/illustration/b9493b6d-c84f-470e-a4fb-e2a4e5fbd69c.png" width=700 align="center"></p>
<p align="center"><i>PCA of the available colors in the colorspace</i></p>

We can now see that the point cloud takes the shape of a bicone! Often, these principal components—the axes of the projection planes—carry meaningful interpretations. In our case, it's quite clear: the first principal component corresponds to lightness, while the second and third components together define hue and chroma.

From this new perspective, we can observe two interesting things.

First, there appears to be a gap in hue. In the right figure, a 'slice' seems to be missing from the circular distribution—specifically between green and yellow. A colored pencil with a delicate yellow-green shade, something like `#B7CR4B`, is absent. Maybe intentional, because such a hue can be easily obtained by blending other colors anyways? 

The other notable feature is how dense the point cloud becomes at low saturation, especially at low brightness levels. In the left plot, we can see the dark peak of the cone— like a pole where many dark gray colors converge. I wasn't aware there are so many different types of gray, particularly dark ones, yet they all appear almost identical. And that's a problem!

When processing particularly dark, hazy areas of a photo, each pixel may have a slightly different color due to noise, lighting conditions, and other factors. Our program will now select the best-fitting gray from its extensive palette, with each shade having a slightly different hue. While the difference between a dark gray with a hint of violet and one with a touch of lavender for example is barely noticeable in the final result, the color-pencil-only version is heavily affected by colorful noise—something I like to refer to as "Migraine Artifacts".

<p align="center">
<img  src="https://github.com/LukasMoer/The-Basalt-Column/blob/main/illustration/35effc1d-eed9-4c8f-aedf-6dd90dfcb815.png" width=450 align="center"></p>
<p align="center"><i>Example for "migraine noise" on a photo of a volcanic rock. The image (top right) is in general very dark and lacking color. The color pencil-only (bottom right) we would have to draw would be insanely noisy. At the same time, if we simply desaturate the image (top left), we would get a nice result already with as little as 4 pencils</i></p>
