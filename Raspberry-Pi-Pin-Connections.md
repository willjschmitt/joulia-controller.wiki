There are six pins to connect between the Raspberry Pi and the hardware.

Refer to http://pi4j.com/pins/model-2b-rev1.html for the pinout.

# Power Connection
Power is sourced from 5V DC power supply to run the Raspberry Pi. We bypass the normal power supply (and onboard voltage regulator) by connecting power directly to pins rather than using the micro USB plug.
* + Connection (Red Wire) should be connected from Pin 2 (5.0 VDC Power) to the 5Vdc power supply positive terminal
* - Connection (Black Wire) should be connected from Pin 6 (Ground) to the 5Vdc power supply negative, which should be a common ground with the rest of the measurement system

# Solid State Relay (SSR) Signals
GPIO pins are used in output mode to turn the big SSRs on and off to turn power on and off to the heating element and pump
* Pump: Pin 11 (GPIO 0) to the Pump SSR lead
* Heating element: Pin 13 (GPIO 2) to the Heading Element SSR lead

# I2C Communication with Arduino
We use an Arduino to perform the ADC (analog to digital converter) measurements, and then retrieve it using I2C communication. I2C works by the Raspberry Pi working as an I2C master, and the arduino working as an I2C slave at address `0x0A`.
* SDA: Connect the SDA pins together - Raspberry Pi Pin 3 (GPIO 8/SDA1 - I2C) to Arduino Pin A4
* SCL: Connect the SCL pins together - Raspberry Pi Pin 5 (GPIO 9/SCL1 - I2C) to Arduino Pin A5