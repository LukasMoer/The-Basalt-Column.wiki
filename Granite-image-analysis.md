The following image from Wikipedia shows a close-up of a slice of granite. I suppose the field of view is approximately 55 mm.


<p align="center">
<img  src="https://github.com/LukasMoer/The-Basalt-Column/blob/main/3dscan/horse.png" width=400 align="center"></p>
<p align="center"><i>File:French granite.jpg. (2024, November 9). Wikimedia Commons. Retrieved November 18, 2025, from https://commons.wikimedia.org/w/index.php?title=File:French_granite.jpg&oldid=954806521. </i></p>

We can recognize the three minerals that granite consists of: biotite (black), quartz (gray), and orthoclase (white).

Out of curiosity, let's try to extract information about mineral proportions, grain size, and isotropy. It's all in this image! Of course, we could take the traditional route i.e. to  measure individual grains by hand and count pixels belonging to each mineral based on their color. But that quickly becomes tedious and involves lots of subjective judgment: Where exactly does one grain stop and the next begin? Is that gray patch a bright bit of quartz or a slightly darker feldspar?

So instead, we will use a few standard image-analysis tools, namely histograms, autocorrelation functions, and Fourier transformations. The nice thing about these is that they work systematically. They deliver reproduceable results, and dont depend on my inputs.

# Historigram
Here