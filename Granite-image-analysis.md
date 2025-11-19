The following image from Wikipedia shows a close-up of a slice of granite. I suppose the field of view is approximately 55 mm.


<p align="center">
<img  src="https://upload.wikimedia.org/wikipedia/commons/8/81/French_granite.jpg" width=400 align="center"></p>
<p align="center"><i>Source: French granite.jpg. (2024, November 9). Wikimedia Commons. Retrieved November 18, 2025, from https://commons.wikimedia.org/w/index.php?title=File:French_granite.jpg&oldid=954806521. </i></p>

We can recognize the three minerals that granite consists of: biotite (black), quartz (gray), and orthoclase (white).

Out of curiosity, let's try to extract information about mineral proportions, grain size, and isotropy. It's all in this image! Of course, we could take the traditional route i.e. to  measure individual grains by hand and count pixels belonging to each mineral based on their color. But that quickly becomes tedious and involves lots of subjective judgment: Where exactly does one grain stop and the next begin? Is that gray patch a bright bit of quartz or a slightly darker feldspar?

So instead, we will use a few standard image-analysis tools, namely histograms, autocorrelation functions, and Fourier transformations. The nice thing about these is that they work systematically. They deliver reproduceable results, and dont depend on my inputs.

# Historigram
I turned the photo above into a grayscale image to simplify matters. Instead of three values (R,G,B) we now only have a value, ranging from 0-255 for brightness assigned to each pixel. If we count how often each value, we get the following distribution:

But the individual peaks of each mineral are not distinguishable, since they overlap and blend together due to noise and blur. 
What we can do now, is to find out what the individual peaks would look like, by selecting a few samples of each mineral and consider their individual historigram:


We can reconstruct the distribution of granite by adding these components up. For that purpuse, all historigrams have to be normalized first, so they dont depict a total number of pixels, but a probability density instead, so the sum of each distribution shall be 1.

$$f_{granite} = x_{quarz} \cdot f_{quarz} + x_{feldspar} \cdot f_{feldspar} + x_{biotite} \cdot f_{biotite}$$

where the $x$ are weighting factors representing the fraction of each mineral, with the condition $x_{quarz}+x_{feldspar}+x_{biotite} = 1$
and $f_i$ are the normalized distributions with the condition $\sum f = 1$. We will fit the historigram of granite by varying the weighting factors. The fit looks slightly different since the peaks are still more distinguishable - the "diffusion" by ambiguous pixels is still missing.

We get the following composition as a result: