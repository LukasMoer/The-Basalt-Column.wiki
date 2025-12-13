The following image shows a polished granite surface. The the image size corresponds to 9 cm x 9 cm.
<p align="center">
<img  src="https://github.com/LukasMoer/The-Basalt-Column/blob/main/granite/granit_9cm.png" width=400 align="center"></p>
<p align="center"></p>

We can recognize the three minerals that granite consists of: biotite (black), quartz (gray), and feldspar (white or reddish).

Out of curiosity, let's try to extract information about mineral proportions, grain size, and isotropy. It's all in this image! Of course, we could take the traditional route i.e. to  measure individual grains by hand and count pixels belonging to each mineral based on their color. But that quickly becomes tedious and involves lots of subjective judgment: Where exactly does one grain stop and the next begin? Is that gray patch a bright bit of quartz or a slightly darker feldspar?

So instead, we will use a few standard image-analysis tools, namely histograms, autocorrelation functions, and Fourier transformations. The nice thing about these is that they work systematically. They deliver reproduceable results, and dont depend on my inputs.

# Historigram
I turned the photo above into a grayscale image to simplify matters. Instead of three values (R,G,B) we now only have a value, ranging from 0-255 for brightness assigned to each pixel. If we count how often each value, we get the following distribution:
<p align="center">
<img  src="https://github.com/LukasMoer/The-Basalt-Column/blob/main/granite/hist_measured2.png" width=400 align="center"></p>
<p align="center"><i>Historigram of the pixel values</i> </p>

But the individual peaks of each mineral are not distinguishable, since they overlap and blend together due to noise and blur. 
What we can do now, is to find out what the individual peaks would look like, by selecting a few samples of each mineral and consider their individual historigram:

<p align="center">
<img  src="https://github.com/LukasMoer/The-Basalt-Column/blob/main/granite/samples.png" width=400 align="center"></p>
<p align="center"><i>Selected Samples and their historigram.</i></p>


We can reconstruct the value distribution of granite by adding these components up. For that purpuse, all historigrams have to be normalized first, so they dont depict a total number of pixels, but a probability density instead, so the sum of each distribution shall be 1.

$$f_{granite} = x_{quarz} \cdot f_{quarz} + x_{feldspar} \cdot f_{feldspar} + x_{biotite} \cdot f_{biotite}$$

where the $x$ are weighting factors representing the fraction of each mineral, with the condition $x_{quarz}+x_{feldspar}+x_{biotite} = 1$
and $f_i$ are the normalized distributions with the condition $\sum f = 1$. We will fit the historigram of granite by varying the weighting factors. The fit looks slightly different since the peaks of the samples are sharper and thus higher. The "broadening" by ambiguous pixels and noise is still missing.

<p align="center">
<img  src="https://github.com/LukasMoer/The-Basalt-Column/blob/main/granite/hist_fit2.png" width=400 align="center"></p>
<p align="center"><i>Fit of the granite's value distribution</i> </p>
<p align="center">
<img  src="https://github.com/LukasMoer/The-Basalt-Column/blob/main/granite/hist_components2.png" width=400 align="center"></p>
<p align="center"><i>Comoponents of the fit</i> </p>

We obtain the following composition as a result:
* 60% Feldspar
* 33% Quarz
* 7% Biotite

# Autocorrelation
The autocorrelation of a signal (e.g. an image, a height profile, a voltage signal) is defined as the convolution with itself. But I rather like to think of it as this: How well does a signal still match a copy of itself, if you shift it for a distance $\tau$? Here is a little visualization for two different images:
<p align="center">
<img  src="https://github.com/LukasMoer/The-Basalt-Column/blob/main/granite/autocorellation.gif" width=250 align="center"></p>
<p align="center"><i>Visualization of convolution for two different images</i> </p>
 
The images are multiplied with their own copies. Since a black pixel equals a value of 0 and a white pixel is 1, the image resulting from multiplication can only become darker than the original. The overall brightness of the resulting image is the autocorrelation for a given shift. The dependency of this overall brightness on the shift $\tau$ is called the autocorrelation function.

Note how the first image with the small grains flashes up in a moment of overlap! This is very typical for autocorelation functions, the brightness decays very rapidly, so that you only see a brief flash here. Eventually it becomes overall a bit darker, and the details mash up. The image below however still remains quite true to the original. After all, the less is going on in the image, the less change is noticeable when moving away from a point. In the extreme case of a plain white image, nothing would change at all. 

Does that mean the autocorelation function can be used to estimate the average feature size?! It absolutely does and it's a wonderful method! It can be used in Atomic Force Microscopy to quantify the size of nanostructures [1,2]. Another interresting example is the automatic measurement of sand's grainsize by images [2]. 

I wrote a little <a href="https://github.com/LukasMoer/The-Basalt-Column/blob/main/granite/autocorellation.py">pythons script</a> for the computation of the Autocorellation function via discrete Fourier transform and utilizing the convolution theorem. The metric we want is the so-called correlation length $\xi$. It is defined as the distance after which the autocorrelation function decreased down to 1/e≈37% of its starting value. The correlation length is then multiplied by a factor 3-4 to obtain the crystal size (unfortunately this factor is quite a source of uncertainty)

<p align="center">
<img  src="https://github.com/LukasMoer/The-Basalt-Column/blob/main/granite/acf.png" width=350 align="center"></p>
<p align="center"><i>Computed autocorrelation function</i> </p>

For my Photo, the obtained result for the grainsize is **(5.8** $\pm$ **1.7)mm**. Is this plausible? We can easily verify that by draing a 5.8 mm scale bar into the photo and see weither it overall matches the size of the grains:

<p align="center">
<img  src="https://github.com/LukasMoer/The-Basalt-Column/blob/main/granite/scalecheck.png" width=250 align="center"></p>
<p align="center"><i>Calculated grain size as a red bar, compared to the granite's grains</i> </p>

I think these 5.8mm are indeed representative.

# Fourier Transformation

Lastly, we will take a look the isotropy of this granite by using 2D Fourier transformation. When we talk about isotropy, we mean that the features in the material have no preferred orientation and look more or less the same in every direction.

Granite is isotropic due to the conditions under which it forms. It crystallizes from magma that cools slowly at depth, never getting near the surface. The lithostatic pressure, i.e. the weight of all the rock above, is exerted equally from all directions, much like hydrostatic pressure in a fluid. Under such symmetric conditions, the mineral grains grow without any prefered direction.

However, things become more interesting under certain tectonic situations where the forces are not the same from every direction and the rock experiences stress. The grains can be deformed and flattened by the stress, resulting in a structure with a preferred orientation. This is how gneiss forms. And if in addition, temperatures rise high enough during this process, the granite to partially melts and recrystallize. This is how migmatite forms. Both gneiss and migmatite have an anisotropic structure


<p align="center">
<img  src="https://github.com/LukasMoer/The-Basalt-Column/blob/main/granite/metamorph.jpg" width=600align="center"></p>
<p align="center"><i>Left: Migmatite. Right: Gneiss.</i> 
<p align="center"><sup> Sources: Legt image: User “Dake~Commonswiki.” (2005). View of polished Migmatite Colibri. Wikimedia Commons. https://commons.wikimedia.org/wiki/File:Migmatite_colibri.jpg License: CC BY-SA 3.0 http://creativecommons.org/licenses/by-sa/3.0 . Right image: Grobe, H. (2019). Gneis with mica. Wikimedia Commons. https://commons.wikimedia.org/wiki/File:Gneis-mica-shist_hg.jpg License: CC BY 4.0 https://creativecommons.org/licenses/by/4.0</sup> </p>

You can recognize a certain alignment of the grains in both images, but it is more pronounced for the migmatite. But that's just a qualitative observation, which you cant place in a scatter plot. We need to mold this into a single number, into some kind of metric. For that purpose, i used the 2D-Fourier transformation. I obtained the following power spectra from the images by using the free software Gwyddion. 


<p align="center">
<img  src="https://github.com/LukasMoer/The-Basalt-Column/blob/main/granite/fourier.png" width=600 align="center"></p>
<p align="center"><i>Fourier transform of granite (left), gneiss (middle) and migmatite (right). </i> </p>

They all look like round white spots with a smooth but still distinctive boundary. We can outline these features with ellipses and measure their axis ratios. And with these, we have a single number to summarize the isotropy of the image! The obtained aspect ratios listed in the figure above are very representative of our visual observation: Our Granite is mostly isotropic, the displayed gneiss is still somewhat isotropic and the migmatite is definitively anistotropic, with an aspect ratio of 2.1.

# References

[1] Gredig, T., Silverstein, E. A. & Byrne, M. P. (2013). Height-Height Correlation Function to Determine Grain Size in Iron Phthalocyanine Thin Films. Journal Of Physics Conference Series, 417, 012069. https://doi.org/10.1088/1742-6596/417/1/012069

[2] Labat, S., Guichet, C., Thomas, O., Gilles, B. & Marty, A. (2002). Microstructural analysis of AU/NI multilayers interfaces by SAXS and STM. Applied Surface Science, 188(1–2), 182–187. https://doi.org/10.1016/s0169-4332(01)00739-5

[3] Cheng, Z., & Liu, H. (2015). Digital grain-size analysis based on autocorrelation algorithm. Sedimentary Geology, 327, 21–31. https:/doi.org/10.1016/j.sedgeo.2015.07.008