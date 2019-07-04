
#### This chapter covers the method and reason of the sensor choice.
***

## Desired data
The sensors on the system are crucial to operating the autonomous inspection AUV. They are used to determine where to go, where the AUV is and, most importantly, for performing the inspection. The required data can thus be summed up to the following list: 
* Position of the AUV (roll, pitch, yaw & x-y-z position)
* Visual input (For performing inspection and determining where to go)
* Distance measurement (For close up navigation and collision avoidance)

## Sensors located on the system
Luckily, some of the sensors required to collect the desired data are already situated on the AUV. Namely, a GPS and an IMU. These sensors can be used to determine the AUV position and orientation, leaving only the visual input and the distance measurement.

The visual input will have to come from a type of camera. The type of camera will be determined by it’s usage on the system. Since the camera needs to be able to perform a close range damage inspection and long range turbine detection, a regular CMOS camera with autofocus will therefor be the best solution. 

Distance measurement can be done with a number of sensors. In the case of the autonomous inspection AUV, the maximum working range would be around 5 meter. At that range, nearly all measurement sensors would suffice. Therefor, other factors where taken in to account, being; size, weight, cost and ease of use. After selections with these requirements, the ultrasound sensor came out on top.

## UAV sensors
As mentioned above, the UAV itself contains an IMU and a GPS. For close range navigation the IMU data can be used to steer the system over a turbine blade along the desired path. As for the GPS, it can be used to track and adjust the path towards a turbine during long range navigation.

Since the specific sensor types depend on the UAV used, they will not be discussed. 


## The camera

### Requirements
To overcome the issue of bringing the turbine blade in focus, a camera with autofocus will be chosen. After discussing, it was decided that either a web- or action-cam would be best suited. To then determine which specific camera would be best, the camera requirements and working conditions were constructed.
The conditions set to the detection surface are as follows:

Minimal detectible surface size = 1000 mm² 
* Round spot with minimal surface size = Spot diameter of 35.68 mm
* Crack with minimal length-width ratio of 3:1 and minimal surface size = 18.25x54.8 mm

Noise filtering on image with 3x3 structure
* Pixel margin of ±2 pixels = 7x7 structure
* Maximum mm per pixel = (18.25/7) 2.6 mm per pixel

The required field of view can be determined from the working distance and the size of the blade.

* Minimal WD = 1.5 meter
* Maximum WD = 3.0 meter
* Widest part of turbine blade (with 0.2 meter margin) = 3.7 meter

The minimal field of view over the x-axis should be 3.9 meter at a working distance of 3 meter. The field of view over the y-axis is not important.


### Comparison


<table class="tableizer-table">
<thead><tr class="tableizer-firstrow"><th>Naam:</th><th>Hoek (x-as)</th><th>Hoek (y-as)</th><th>Resolutie (x)</th><th>Resolutie (y)</th><th>FoV(x)</th><th>WD</th><th>mm/pixel (x)</th><th>FoV(y)</th><th>mm/pixel (y)</th><th>WD</th><th>FoV(x)</th><th>mm/pixel (x)</th><th>FoV(y)</th><th>mm/pixel (y)</th><th>Prijs [€]</th></tr></thead><tbody>
 <tr><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>3900</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>1500</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td>Logitech C920</td><td>70.42</td><td>43.2</td><td>1920</td><td>1080</td><td>-</td><td>2763.28</td><td>2.03</td><td>1094.06</td><td>1.01</td><td>-</td><td>1058.53</td><td>0.55</td><td>593.89</td><td>0.55</td><td>Gratis (lectoraat)</td></tr>
 <tr><td>Logitech BRIO 4K (Wide)</td><td>82.1</td><td>52.2</td><td>4096</td><td>2160</td><td>-</td><td>2239.27</td><td>0.95</td><td>1097.01</td><td>0.51</td><td>-</td><td>1306.23</td><td>0.32</td><td>734.84</td><td>0.34</td><td>167,-</td></tr>
 <tr><td>Logitech BRIO 4K (Narrow)</td><td>70.42</td><td>43.3</td><td>4096</td><td>2160</td><td>-</td><td>2763.28</td><td>0.95</td><td>1096.85</td><td>0.51</td><td>-</td><td>1058.53</td><td>0.26</td><td>595.41</td><td>0.28</td><td>&nbsp;</td></tr>
 <tr><td>GoPro Hero 5 (Narrow 4:3)</td><td>64.6</td><td>49.1</td><td>1280</td><td>960</td><td>-</td><td>3084.59</td><td>3.05</td><td>1408.98</td><td>1.47</td><td>-</td><td>948.26</td><td>0.74</td><td>685.17</td><td>0.71</td><td>329,-</td></tr>
 <tr><td>GoPro Hero 5 (Medium 4:3)</td><td>85.6</td><td>72.2</td><td>1920</td><td>1440</td><td>-</td><td>2105.81</td><td>2.03</td><td>1535.58</td><td>1.07</td><td>-</td><td>1389.02</td><td>0.72</td><td>1093.82</td><td>0.76</td><td>&nbsp;</td></tr>
 <tr><td>GoPro Hero 5 (Wide 4:3)</td><td>122.6</td><td>94.4</td><td>2704</td><td>2028</td><td>-</td><td>1067.59</td><td>1.44</td><td>1152.89</td><td>0.57</td><td>-</td><td>2739.81</td><td>1.01</td><td>1619.85</td><td>0.8</td><td>&nbsp;</td></tr>
 <tr><td>GoPro Hero 5 (Narrow 16:9)</td><td>64.4</td><td>37.2</td><td>1920</td><td>1080</td><td>-</td><td>3096.55</td><td>2.03</td><td>1042.1</td><td>0.96</td><td>-</td><td>944.6</td><td>0.49</td><td>504.81</td><td>0.47</td><td>&nbsp;</td></tr>
 <tr><td>GoPro Hero 5 (Medium 16:9)</td><td>94.4</td><td>55</td><td>2704</td><td>1520</td><td>-</td><td>1805.72</td><td>1.44</td><td>940</td><td>0.62</td><td>-</td><td>1619.85</td><td>0.6</td><td>780.85</td><td>0.51</td><td>&nbsp;</td></tr>
 <tr><td>GoPro Hero 5 (Wide 16:9)</td><td>118.2</td><td>69.5</td><td>3840</td><td>2160</td><td>-</td><td>1167.05</td><td>1.02</td><td>809.61</td><td>0.37</td><td>-</td><td>2506.32</td><td>0.65</td><td>1040.59</td><td>0.48</td><td>&nbsp;</td></tr>
 <tr><td>RunCam 2</td><td>108.4</td><td>92.2</td><td>1920</td><td>1440</td><td>-</td><td>1406.38</td><td>2.03</td><td>1461.45</td><td>1.01</td><td>-</td><td>2079.8</td><td>1.08</td><td>1558.73</td><td>1.08</td><td>70,50</td></tr>
 <tr><td>Foxeer Mix</td><td>157.1</td><td>140.4</td><td>1920</td><td>1080</td><td>-</td><td>394.96</td><td>2.03</td><td>1097.04</td><td>1.02</td><td>-</td><td>7405.81</td><td>3.86</td><td>4166.41</td><td>3.86</td><td>61,70</td></tr>
 <tr><td>defender c090</td><td>44.35</td><td>34</td><td>640</td><td>480</td><td>-</td><td>4784.3</td><td>6.09</td><td>1462.71</td><td>3.05</td><td>-</td><td>611.38</td><td>0.96</td><td>458.6</td><td>0.96</td><td>Gratis</td></tr>
 <tr><td>Logitech C615</td><td>66.6</td><td>38.7</td><td>1920</td><td>1080</td><td>-</td><td>2968.59</td><td>2.03</td><td>1042.49</td><td>0.97</td><td>-</td><td>985.32</td><td>0.51</td><td>526.76</td><td>0.49</td><td>Gratis</td></tr>
</tbody></table>

### **Conclusion**
The Logitech C615 camera was chosen

## Ultrasound sensor


