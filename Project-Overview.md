**Introduction**

The main idea behind this project is to show case the different things you can do as an electrical or computer engineer. By showing students that come to tour the school this project the hope is that it will attract them to the Electrical and Computer Engineering department. This project is also a piece of artwork for the department offices as it is very appealing to the eyes and flashy.

**Design**

The overall design of this project is an infinity well that encompasses a LED matrix in the center and has a sound bar on top. 

![](https://github.com/tizzanaj/EngineeringDisplay/blob/master/ProjectImage.PNG)

The frame is made out of wood and houses all of the electrical components behind the LED Matrix. Then to create the infinity well illusion there is a one way mirror in the back and then a two way mirror in the front with a LED strip that runs between the two which is then reflected back and forth giving the illusion of a tunnel. The front of the frame is on hinges so that it is easy to open up the frame and work on the electronics.

**Components**

![](https://github.com/tizzanaj/EngineeringDisplay/blob/master/Components.jpg)

When building this project we used several different components to control the LED matrix and the LED strip.

**Component List**
* 4-- 64x32 RGB LED Matrix 4mm pitch
* 1-- CHINLY AC 110V to DC5V 60A 300W
* 1-- Raspberry PI 3 Model B
* 1-- Adafruit RGB Matrix HAT + RTC for Raspberry Pi - Mini Kit
* 1-- VIZIO SB2920-C6 29-Inch 2.0 Channel Sound Bar
* 1-- 24 in. x 36 in. x 0.1875 Acrylic Two-way Mirror
* 1-- 24 in. x 36 in. x .118 in. Acrylic Mirror
* 1-- Two way mirror film 24inx36in
* 1-- ALITOVE 5m WS2812B Individually Addressable LED Strip Light 16.4ft 300
* 1-- HDMI to RCA adaptor
* 1-- 6 plug power strip
* 2-- raspberry pi power supply
* 1-- Arduino Uno

**Implementation**

With all of these components they were assembled together with the Raspberry Pi and the matrix hat controlling the LED matrix and the Arduino controlling the LED strip. The power supply is used to power the LED matrix and the LED strip. The master controller is the Raspberry Pi and it communicates to the Arduino via USB serial communication. The entire project is controlled based on sound so the audio as the screen is changing to the sound is being played through the sound bar.

**Sound Analysis**

The sound is analyzed using [C.A.V.A.](https://github.com/karlstav/cava/) which is another github repository. Then based on the data taken from C.A.V.A. the LED matrix and the LED strip change accordingly.

**Display Modes**

The Project has five modes three of which go to music and the other two are just standby modes. The first mode is an array of ones and zeros that go to the music. The idea behind this is to show how ones and zeros are the basis of all of electrical and computer engineering. 

![](https://github.com/tizzanaj/EngineeringDisplay/blob/master/Array.jpg)

The second mode is an equalizer that shows the frequency analysis of both the left and right channel of the audio being played.

![](https://github.com/tizzanaj/EngineeringDisplay/blob/master/Equalizer.jpg)

The third mode is one of the standby modes and it shows the ECE acronym and also mirrors the infinity well.

![](https://github.com/tizzanaj/EngineeringDisplay/blob/master/ProjectImage.PNG)

The fourth mode is a piano that presses keys based on the frequencies of the song.

![](https://github.com/tizzanaj/EngineeringDisplay/blob/master/Piano.jpg)

The fifth and final mode is just another standby mode that has ones and zeros floating across the screen for when no music is playing.

![](https://github.com/tizzanaj/EngineeringDisplay/blob/master/OneZero.jpg)
