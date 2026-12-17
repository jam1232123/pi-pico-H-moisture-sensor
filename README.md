here is list of parts:
1x pi pico H
1x capacitive moisture sensor
1x 16x2 LCD (with I2C backpack)
selection of small jumper wires

Wiring
Soil moisture sensor
- VCC → 3V3(OUT) on the Pico
- GND → GND
- AOUT → GP26 (ADC0)
LCD screen
- PWR -> VBUS pin 40
- GND → GND
- SDA → GP14
- SCL → GP15
i personally wired the ground wires seperate but i think it will work if they use the same pin
gp 26 is used for the moisture sensor

the sensor will need setup it is going to be slow and time consuming but is very worth it if done correctly 
test in terminal first i reccomend using thonny IDE
