## NEED STATEMENT:

ELECTRONIC FLOWER

***

## PERTINENT INFORMATION GATHERING
(1).** Reference Link**-

1. the explore of design and production of amazing animatronic flowers:https://youtu.be/A3wpNoZmb7Y
2. Ever Blooming Mechanical Tulip:https://create.arduino.cc/projecthub/jiripraus/ever-blooming-mechanical-tulip-1b0323
3.Blue Bloom : 3D printed Mechanized flower: https://youtu.be/HCqdY5u-bic
5.https://www.youtube.com/watch?v=5KxzI7kZFfo&t=288s
6.https://www.youtube.com/redirect?event=video_description&redir_token=QUFFLUhqbFpYT1V4aUp3MERoNGFWTGpIWHd4SFhxSHZXQXxBQ3Jtc0trcWZwRWdobm91MnpaODcxWlo2Mm44bE1fdHI1b2lneC1yRG5NVTdpa1VpdmtYWEdCNFl4MEwtRE56SVNJckJ5cUwwZzlxZEN5LUNaWm14VGswcjdFVGpFbkNxUmNBREx0eTZUTElEaXZJejhrek10dw&q=https%3A%2F%2Fwww.keithnewsteadautomata.com%2F&v=qG7qTXxF7x8
7.Built using simple DC [servos](https://en.wikipedia.org/wiki/Servomechanism).


(2).** Abstract**-




![FLOWER](https://user-images.githubusercontent.com/104896293/169012779-0232c9a6-7d3a-49c7-876c-b7faad7cd953.jpg)



Similar to a flower, the robotic flower contains components such stems and leaves, with small sensors and effectors embedded in the structure. The flower robot developed at Carnegie Mellon University utilized a seven degree of freedom structure, with one used to move the stem towards the left and right, and six other for moving the leaves. The base structure of the robot actuates the leaves, and uses the IR sensors built in on three of its petals to track objects.

As a smart home service robot, the flower robot has various intelligent functions, such as moving mechanism, sensing ability, and home appliance functions. Especially, the moving function is very important function among the various function. The moving function of flower robot consists of the blooming of flower, the swaying of the stem and the stirring of the leaves in the wind.  Using SMA actuator, we can design and fabricate the stem structure with 8 mm of diameter and 6-8 inches of length. 

1.IR SENSOR electrical overview-

![image](https://user-images.githubusercontent.com/104889271/169020203-b0b9a740-edb2-441f-a6cc-82f2c603c65e.png)


*LDR's(Light dependent resistor) or photoresistors-

These  are used to sense the ambient light in the room. LDR's are common, easy to acquire components. Their effectiveness is dependent on the amount of lighting in a room. So for this project we will make use of a potentiometer and a Wheatstone bridge to ensure that we get the right sensitivity and stability in the sensor.

*Sensor boards-
 It is made up with separate circuit board for the amplifier circuits which are used to condition signals from the the LDR sensors, the Microphone and the output to the buzzer.

*Buzzer-
A simple buzzer circuit will be connected so that our bot will also be able to make sounds.

*Microphone-
An electret microphone will be used to sense sound. For the microphone to work we will need to make use of an amplifier to generate a signal large enough to be recognized by the arduino.

*IR receiver-
The IR transmitting remote is used to transmit data to the receiver and works the same as the remotes for the aforementioned devices. It allows the rover to be controlled with an IR remote. The IR receiver used is a TSOP382 which is found in many common appliances/devices such as TV's,DVD players, sound systems, air conditioners etc.


2.LED LIGHTS-


![robotic flower with led](https://user-images.githubusercontent.com/104896293/169022986-b32ea9ea-fd25-4039-9c69-29934fbac2f0.jpg)



LED stands for light emitting diode. LED lighting products produce light up to 90% more efficiently than incandescent light bulbs. How do they work? An electrical current passes through a microchip, which illuminates the tiny light sources we call LEDs and the result is visible light. To prevent performance issues, the heat LEDs produce is absorbed into a heat sink.

The useful life of LED lighting products is defined differently than that of other light sources, such as incandescent or compact fluorescent lighting (CFL). LEDs typically do not “burn out” or fail. Instead, they experience ‘lumen depreciation’, wherein the brightness of the LED dims slowly over time. Unlike incandescent bulbs, LED “lifetime” is established on a prediction of when the light output decreases by 30 percent.

LEDs are incorporated into bulbs and fixtures for general lighting applications. Small in size, LEDs provide unique design opportunities. Some LED light fixtures may have LEDs built in as a permanent light source. There are also hybrid approaches where a non-traditional “bulb” or replaceable light source format is used and specially designed for a unique fixture. LEDs offer a tremendous opportunity for innovation in lighting form factors and fit a wider breadth of applications than traditional lighting technologies.


3. Types of motors-

The most common types of motors used in robotics are the stepper motor, the servo motor, the brushed DC motor, the brushless DC motor, AC Induction Motors, and the AC synchronous motors.

1.STEPPER MOTOR-


![stepper-motor](https://user-images.githubusercontent.com/104896293/169025696-adcfb41a-4c29-43b6-9f69-278a719c4d80.jpg)


The stepper motor rotor is a permanent magnet, when the current flows through the stator winding, the stator winding to produce a vector magnetic field. The magnetic field drives the rotor to rotate by an angle so that the pair of magnetic fields of the rotor and the magnetic field direction of the stator are consistent. When the stator's vector magnetic field is rotated by an angle, the rotor also rotates with the magnetic field at an angle. Each time an electrical pulse is input, the motor rotates one degree further. The angular displacement it outputs is proportional to the number of pulses input and the speed is proportional to the pulse frequency. Change the order of winding power, the motor will reverse. Therefore, it can control the rotation of the stepping motor by controlling the number of pulses, the frequency and the electrical sequence of each phase winding of the motor.












