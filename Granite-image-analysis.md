The following image the polished surface of granite. The the image size corresponds to 9 cm x 9 cm.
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

Note how the first image with the small grains flashes up in a moment overlap! This is very typical for autocorelation functions, the brightness decays very rapidly, so that you only see a brief flash here. Eventually it becomes overall a bit darker, and the details mash up. The image below however still remains quite true to the original. After all, the less is going on in the image, the less change is noticeable when moving away from a point. In the extreme case of a plain white image, nothing would change at all. 

Does that mean the autocorelation function can be used to estimate the average feature size?! It absolutely does and it's a wonderful method! I wrote a little pythons script for the computation via discrete Fourier transform and utilizing the convolution theorem.

