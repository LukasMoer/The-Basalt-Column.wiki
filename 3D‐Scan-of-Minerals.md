<p align="center">
<img  src="https://github.com/LukasMoer/The-Basalt-Column/blob/main/3dscan/coelestine.jpg" width=350 align="center"></p>

# Motivation

In the first weeks of the Covid-19 lockdown, the newspapers were all excited about virtual museum tours. Let it be high-resolution images of paintings, 360° views of the interior or in some cases– and this really caught my attention- these gorgeous, high-detail 3D models of their exhibits. You could examine the pieces as if you were holding them in your hand, spin them around, and consider perspectives you’d never see in real life because there’s always a glass case in the way. It was (and still is) fantastic. Naturally, I wanted to do the same thing with my mineral collection.

Buying a scanner is not an option: Professional scanners are incredible costly. However, many cheap DIY alternatives emerged from the 3D-printing community. Still, these setups often require Time-of-flight distance sensors, servo motors, an Arduino for control and 3D printed parts.  Others use stereoscopy, where two cameras take pictures and spatial data is deduced from the parallax of each pixel. The difficulty here is to figure out which pixel in one image corresponds to a given pixel in the other. This “correspondence problem” is something our brains solve all the time without us noticing. But for a computer, it can be a challenge. Matters are complicated further when a pixel doesn’t have any corresponding partner at all because the object blocks the view from one camera.

# Approach
So I decided to try a really simple approach, something I actually learned from woodcarving. When you carve wood, the first thing you do is draw the outline on the block. Then you chop away everything outside the lines. You don’t get the final sculpture, of course, but you do get a rough shape that’s at least pointing in the right direction.

<p align="center">
<img  src="https://github.com/LukasMoer/The-Basalt-Column/blob/main/3dscan/horse.png" width=400 align="center"></p>
<p align="center"><i>First steps of carving: Drawing the outlines on the block.</i></p>

In the figure, above, I only used two projections: the front and the side. But why stop at two? What happens if we take outlines from all sorts of different directions? Wouldn’t that result in the intented shape?

That’s the whole idea behind the method. You start with some big virtual block of wood, and then carve away everything that doesn’t fit the silhouette from each viewpoint. Another way to look at it is the opposite: instead of cutting material away, you can take each silhouette and extrude it into space, like pulling a flat shape into a long slab. Then you take the intersection of all those slabs. Whatever’s left inside all of them must be part of the object.

<p align="center">
<img  src="https://github.com/LukasMoer/The-Basalt-Column/blob/main/3dscan/durchschnitt.png" width=300 align="center"></p>
<p align="center"><i>Instead of substracting Volume from a filled space, one may also intersect extrusions of the silhouette</i></p>

Apparently this trick already has a name. Wikipedia calls it the “silhouette technique,” and the final shape you get is known as the visual hull.

# Setup
All it takes is a camera (a simple webcam is sufficient for our purposes). The background should have a color that contrasts clearly with the mineral.
For each photograph, the object is rotated by a constant angular increment. In the simplest setup, this rotation can be performed carefully by hand. In more advanced implementations, a servo motor combined with automatic camera triggering may be used.

I chose a design in between: To ensure precise rotational steps, I used a wooden gear as a platform and fixed each position with a small locking pin. The components are still moved manually, but the gear mechanism guarantees accurate alignment.


<p align="center">
<img  src="https://github.com/LukasMoer/The-Basalt-Column/blob/main/3dscan/aufbau.png" width=300 align="center"></p>
<p align="center"><i>My Setup</i></p>

# Data Processing
The most time intense step is to turn each image turning it into a black&white mask, using an image editor like Gimp or Paint. You could save a lot of time by using automatic background removing tools here. The result is a set of black&white silhouette images:

<p align="center">
<img  src="https://github.com/LukasMoer/The-Basalt-Column/blob/main/3dscan/masks.gif" width=300 align="center"></p>
<p align="center"><i>The set of black&white masks</i></p>

We are basically looking at the shadows of the object here. And once we realize that, the big flaw of this technique jumps right out at us: shadows don't show pits, dents, dips and craters on the surface. The silhouette looks the same whether there’s a hollow there or not. Shadows only tell use what sticks out. I'd like to cite Aldo Laurentini here: "_In general, identifying a nonconvex object using a silhouette-based approach implies neglecting some features of its surface_" (1994). Luckily, many rocks and mineral specimen are convex in their shape (at least in my collection). Geodes are problematic however.


   
