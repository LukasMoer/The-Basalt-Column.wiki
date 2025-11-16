# Motivation

In the first weeks of the Covid-19 lockdown, the newspapers were all excited about virtual museum tours. Let it be high-resolution images of paintings, 360° views of the interior or in some cases– and this really caught my attention- these gorgeous, high-detail 3D models of their exhibits.
And it was (and still is) fantastic. You could examine the pieces as if you were holding them in your hand, spin them around, and consider perspectives you’d never see in real life because there’s always a glass case in the way. Naturally, I thought: Well, why can’t I do that with my own mineral collection? Besides, it would bring two benefits:

1)  For some specimen, its difficult to comprehend their shape. Take orthoclase for example: It has a milky white lustre, which is hiding many details in plain sight. If you had a 3D model, you could change the surface texture, draw outlines, colorize the crystal faces- whatever helps to visualize its geometry.

2) Measuring the volume of a specimen. The classic trick is to dunk it in water and measure the buoyancy. That’s fine—unless the thing isn’t waterproof. A 3D scan may be a good approximation of the volume then.

Buying a scanner is not an option: Professional scanners are incredible costly. However, many cheap DIY alternatives emerged from the 3D-printing community. Still, these setups often require Time-of-flight distance sensors, servo motors, an Arduino for control and 3D printed parts.  Others use stereoscopy, where two cameras take pictures and spatial data is deduced from the parallax of each pixel. The difficulty here is to figure out which pixel in one image corresponds to a given pixel in the other.

That “correspondence problem” is something our brains solve all the time without us noticing. But for a computer, it can be a challenge. Matters are complicated further when a pixel doesn’t have any corresponding partner at all because the object blocks the view from one camera.
