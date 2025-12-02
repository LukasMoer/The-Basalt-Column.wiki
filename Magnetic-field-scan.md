The image below shows a specimen of Magnetite, one of the minerals with the strongest natural magnetsm. The small crystals here indeed attract paper clips! But unlike an ordinary bar magnet, which has a clear north- and southpole, this specimens magnetic field is a mess: We have a bunch of many different crystals here, with a different size, magnetization and orientation. This raises many questions: What the does the field looks like? Are all crystals magnetized in the same direction? What happens when crystals are grown together as twins? 

<p align="center">
<img  src="https://github.com/LukasMoer/The-Basalt-Column/blob/main/fieldscan/magnetit.png" width=400 align="center"></p>
<p align="center"><i>My specimen of magnetite from Oruro, Bolivia.</i></p>

I found a wonderful work by Hirokuni Oda and others from 2024: They moved a magnetic field sensor (a tunneling magnetoresistance sensor) along a thin section of basalt rock and scanned the magnetic field, line by line. The resulting image was amazing! Next to a normal photo of the sample, a colorful map of the magnetic field strenght is presented, in which you can recognize spatial flucuations of the field. I made a symbolic sketch, to give a rough idea of such a visualization. To see the actual scans, check out the paper by Oda et al.: https://doi.org/10.1186/s40623-024-02118-0

<p align="center">
<img  src="https://github.com/LukasMoer/The-Basalt-Column/blob/main/fieldscan/map.png" width=400 align="center"></p>
<p align="center"><i>Symbolic sketch of how a magnetic field scan of a rock sample can be visualized. The white spots are cavities. Inspired by Oda et al. (2024)</i></p>

Their work inspired me to make a little DIY-project at home. Im not going to use any special equipment, just stuff i got at hand: A smartphone, a webcam and cardboard. 

# Experimental setup

Most smartphones are equipped with a Hall effect sensor which provides a reasonable sensitivity. The only problem is that we need to measure the x-y-position of the sensor simultaneously to get a nice map! Well, we could build positioning system with actuators, a controller and structural parts to move the phone from coordinate to coordinate, and somehow figure out how to make the microcontroller and the phone communicate with each other, to ascribe a measurement to each position.

<p align="center">
<img  src="https://github.com/LukasMoer/The-Basalt-Column/blob/main/fieldscan/setup.png" width=600 align="center"></p>
<p align="center"><i>Setup: 1- Smartphone, 2-Cardboard, 3-Coaster, 4-Mineral specimen, 5-Webcam, 6-LED</i></p>


But there is a way more easier way to do this: Put a little led-lamp on the phone and track its 2D-position with a webcam. For every frame, we just check where bright spot and thats our coordinates. Vice versa, we could also keep the phone fixed and move the specimen instead, so the influence of the earths magnetic field is constant throughout the measurement.

At this point, I also tried using a Hall-Sensor module for the Arduino instead of the phone, in hopes that it would have a better sensitivity and accuracy than the phone's sensor. However, the phone's sensitivity was still better.

We measure the position of the sample and the magnetic field independently, but still need to connect these two sets of data i.e. assign a field strength to each position. But there is a simple solution: Timestamps! Both the logging app on the phone and the webcam record data with a timestamp. Since both the computer and the phone get their current time from the network time protocoll, we can assume they are both reasonably synchronized. I used a little python script to read the images and extract the position, as well as to find the corresponding field strength in the sensor data.

The mineral specimen must be moved translatory only, which means it must not be rotated. Otherwise, we wouldnt be able to tell where the measurement was taken. For that purpose I drew a grid onto the cardboard and also put the mineral on a coaster. I can now move the coaster with the mineral on it and keep it aligned with the gridlines, to prevent any rotation. Also, the gridlines are a good aid to maintain equidistant points.

<p align="center">
<img  src="https://github.com/LukasMoer/The-Basalt-Column/blob/main/fieldscan/rotation.gif" width=350 align="center"></p>
<p align="center"><i>Rotation of the sample distorts the results because the sensor has as a different relative position to the sample then</i></p>

# Results
It was a hassle to do the scan manually. The sample has to be moved carefully, precisiely and most of all quickly, because the phone is logging all the time and if you dawdle, the file would grow very big soon. Also, each time you take photo, the ambient light must be switched off for better contrast. It took me multiple attempts, and each attempt took around 30 minutes. Well, that's the price to pay for the lack of sophistication in this setup. But the outcome was incredibly rewarding:
  
<p align="center">
<img  src="https://github.com/LukasMoer/The-Basalt-Column/blob/main/fieldscan/Bz.png" width=700 align="center"></p>
<p align="center"><i>Scatterplot of the magnetic field strength in z-direction (Symbol: Bz), measured at many points</i></p>

The magnetic field (Symbol: $\vec B$) is a vector field, meaning it does not just have a magnitude but also a direction in each point, which is charakterized by a component in each direction: the x, y and z component.  We just consider the z-component of the field here, so the one that is pointing out of the plane.
For the x- and y-direction, we could use a 2D vector field plot:

<p align="center">
<img  src="https://github.com/LukasMoer/The-Basalt-Column/blob/main/fieldscan/vectorfield.png" width=500 align="center"></p>
<p align="center"><i>Plot of the x- and y-components of the magnetic field </i></p>

The influence of earth's magnetic field and any other static ambient fields has been removed, by measuring the magentic field background in the absence of the sample and substracting the obtained value from the results.

# Discussion
Frankly, I hoped that more details, like the local field of the individual crystals, would be distinguishable. Instead, we just get one collective, blurry field. Maybe the resolution is just too low. The spacing between the points is around 5mm. Maybe the distance to the sensor (3-4mm) might be too large.

It is also possible that all crystals are magnetized in the same direction. Because when magnetite crystallizes out of a melt, the tiny magnetic dipoles on an atomic scale line up with Earth's magnetic field. This alignment is very robust, as all these microscopic dipoles influence each other to stick to the collective formation. It can only be disbanded if the crystal is heated up to a temperature, at which the thermal "wiggling" of the microscopic dipoles becomes too violent to still keep any orientation. The original alignment may also be lost if a strong magnetic field is applied to the crystals. If a specimen had previous owners, chances are they tried out a magnet on it and altered the magnetization in the process.  

But otherwise, magnetite crystals can preserve the direction of Earth’s magnetic field at the very moment they formed. You may have heard that Earth’s magnetic field has flipped its polarity many times over geological history. That was found by analyzing the magnetization of magnetic minerals in igneous rock!


# References

Oda, H., Kumagai, S., Fujiwara, K., Matsuzaki, H., Wagatsuma, H., Oogane, M., Kubota, H., Fukuyo, N., & Tanimoto, A. (2024). Advancement in scanning magnetic microscopy utilizing high-sensitivity room-temperature TMR sensors for geological applications. Earth Planets and Space, 76(1). https://doi.org/10.1186/s40623-024-02118-0
