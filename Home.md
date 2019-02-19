# Lab 4 - Op Amps

# By: Audley Smith & Stephen Woolums
# Summary
In this lab, we built basic op-amp circuits to learn about their function.
# Materials
Materials used were:
* An op-amp
* Two potentiometers (1K, 10K)
* Eight resistors (8.2K, 1K, 2-68K, 150K, 270K, 330K, 1.5M)
* Some wires
* A DCPS
# Assembly Procedures
1. We assembled the initial circuit and measured the voltages with eight different initial values.
![](https://github.com/AudleySmith2/BAE305-Sp19-Lab4/blob/master/1549918981375.jpg)
2. We assembled the second circuit and measured the voltages with eight different initial values.
![](https://github.com/AudleySmith2/BAE305-Sp19-Lab4/blob/master/1549920008012.jpg)
3. We assembled the third circuit and measured the voltages with eight different initial values.
![](https://github.com/AudleySmith2/BAE305-Sp19-Lab4/blob/master/1550166061435.jpg)
4. We built a voltage follower and tested to see if it worked properly.
![](https://github.com/AudleySmith2/BAE305-Sp19-Lab4/blob/master/1550166061557.jpg)
5. We analyzed a differentiating and integrating op amp to see for how different waves affected the voltage.
# Test Equipment
The multimeter used was a Fluke DMM.
# Test Procedures
After a circuit was built we measured the voltage over the resistor on the op-amp, and measured the voltage from the resistor on the op-amp to the ground.
# Test Results
For circuit 1:

![](https://github.com/AudleySmith2/BAE305-Sp19-Lab4/blob/master/4-1.JPG)

For circuit 2:

![](https://github.com/AudleySmith2/BAE305-Sp19-Lab4/blob/master/4-2.JPG)

For circuit 3:

![](https://github.com/AudleySmith2/BAE305-Sp19-Lab4/blob/master/4-3.JPG)

# Discussion
1. The first circuit was to have Vout = -Vin, which it is very close to. The second circuit has a gain of 40, and the third circuit has a gain of 1500. Circuit 2 sufferes some loss due to the internal resistance of wires used. It is hard to tell with the third circuit due to the high gain causing the circuit to reach max voltage at low Vin. 
2. For our device, our limit seemed to be around eight volts. This is likely due to our DCPS being placed at 8V rather than 12V.
3. The op amps are nearly symmetrical, with only slight losses.
4. The differential and integrating circuits perform the expected results. For the differential circuit, the sine waves become triangle waves, the triangle waves become box waves, and the box waves lay on zero constantly. For the integrating circuit, the box waves become triangle waves, the triangle waves become sine waves, and the sine waves become negative cosine waves.