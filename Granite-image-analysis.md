The following image from Wikipedia shows a close-up of a slice of granite. I suppose the field of view is approximately 55 mm.


<p align="center">
<img  src="https://upload.wikimedia.org/wikipedia/commons/8/81/French_granite.jpg" width=400 align="center"></p>
<p align="center"><i>Source: Walsh, Kevin. (2005). French granite. Wikimedia Commons. Retrieved November 18, 2025, from https://commons.wikimedia.org/w/index.php?title=File:French_granite.jpg&oldid=954806521 File is licensed under Creative Commons Attribution 2.0 Generic (https://creativecommons.org/licenses/by/2.0/deed.en). Link to license: https://creativecommons.org/licenses/by/2.0/deed.en</i></p>

We can recognize the three minerals that granite consists of: biotite (black), quartz (gray), and orthoclase (white).

Out of curiosity, let's try to extract information about mineral proportions, grain size, and isotropy. It's all in this image! Of course, we could take the traditional route i.e. to  measure individual grains by hand and count pixels belonging to each mineral based on their color. But that quickly becomes tedious and involves lots of subjective judgment: Where exactly does one grain stop and the next begin? Is that gray patch a bright bit of quartz or a slightly darker feldspar?

So instead, we will use a few standard image-analysis tools, namely histograms, autocorrelation functions, and Fourier transformations. The nice thing about these is that they work systematically. They deliver reproduceable results, and dont depend on my inputs.

# Historigram
I turned the photo above into a grayscale image to simplify matters. Instead of three values (R,G,B) we now only have a value, ranging from 0-255 for brightness assigned to each pixel. If we count how often each value, we get the following distribution:
<p align="center">
<img  src="https://github.com/LukasMoer/The-Basalt-Column/blob/main/granite/hist_measured.png" width=400 align="center"></p>
<p align="center"><i>Historigram of the pixel values</i> </p>

But the individual peaks of each mineral are not distinguishable, since they overlap and blend together due to noise and blur. 
What we can do now, is to find out what the individual peaks would look like, by selecting a few samples of each mineral and consider their individual historigram:

<p align="center">
<img  src="https://github.com/LukasMoer/The-Basalt-Column/blob/main/granite/samples.png" width=400 align="center"></p>
<p align="center"><i>Selected Samples and their historigram.</i> 
Edited Image. Source of the original: Walsh, Kevin. (2005). French granite. Wikimedia Commons. Retrieved November 18, 2025, from https://commons.wikimedia.org/w/index.php?title=File:French_granite.jpg&oldid=954806521 File is licensed under Creative Commons Attribution 2.0 Generic (https://creativecommons.org/licenses/by/2.0/deed.en). Link to license: https://creativecommons.org/licenses/by/2.0/deed.en</p>


We can reconstruct the value distribution of granite by adding these components up. For that purpuse, all historigrams have to be normalized first, so they dont depict a total number of pixels, but a probability density instead, so the sum of each distribution shall be 1.

$$f_{granite} = x_{quarz} \cdot f_{quarz} + x_{feldspar} \cdot f_{feldspar} + x_{biotite} \cdot f_{biotite}$$

where the $x$ are weighting factors representing the fraction of each mineral, with the condition $x_{quarz}+x_{feldspar}+x_{biotite} = 1$
and $f_i$ are the normalized distributions with the condition $\sum f = 1$. We will fit the historigram of granite by varying the weighting factors. The fit looks slightly different since the peaks of the samples are sharper and thus higher. The "broadening" by ambiguous pixels and noise is still missing.

<p align="center">
<img  src="https://github.com/LukasMoer/The-Basalt-Column/blob/main/granite/hist_fit.png" width=400 align="center"></p>
<p align="center"><i>Fit of the granite's value distribution</i> </p>
<p align="center">
<img  src="https://github.com/LukasMoer/The-Basalt-Column/blob/main/granite/hist_components.png" width=400 align="center"></p>
<p align="center"><i>Comoponents of the fit</i> </p>

We obtain the following composition as a result:
* 58% Feldspar
* 30% Quarz
* 12% Biotite

# Autoco