### ITEMS USED
**_1x_** Cyclone IV E EP4CE115F29C7
**_1x_** Arduino Nano
**_2x_** 4N35 Optocoupler
**_2x_** 10k resistors


### THE PROBLEM
An Arduino Nano does not have the capacity to be connected to a PS/2 keyboard easily and process how its data is being sent. An FPGA, however, has the ability to quickly manipulate exact bits. We designed an SPI to send easy-to-understand signals from the FPGA to the Arduino. This project does not take up much board space on the FPGA, as such most of the FPGA can still be used for any other purpose. In our case, the Arduino uses the bits to control the degree a 9g servo is set to (0 to 180). Since this leaves most of the FPGA this could be implemented into, for example, a game created using the VGA display. The game program could use the servo to display a value to the player.


### SPI INFO
In order for the two boards to communicate, multiple bits are exchanged through 2 digital pins on the Arduino and 2 GPIO pins on the FPGA. These pins 
are voltage regulated via two 4N35 optocouplers and 10K resistors. (pictures of these connections are included in the files) One of these links is a bit used to tell the Arduino a new bit has been sent and can be read. The GPIO pin for this is called "sync" and the digital pin on the Arduino is labeled clkPin. The other link is used to send each bit sequence. The sequences are comprised of 13 bits. the first four sent will always be 1 so the Arduino knows it can start reading. The next 10 are comprised of 1 bit which represents the sign, 1 bit which sets the hundreds place of the position variable, one 4 bit sequence which determines the tens place, and a second 4 bit sequence for the one's place. The sign bit is currently unused in our project, however it is a nice feature to have.


### PS/2 INFO
The process of handling bits from the ps/2 keyboard is handled by the Quartus PS/2 IP. The IP breaks down the data pin into a 2-hex(8bit) code which we 
then parse for the keys we want to function in each piece of our FSM.
The first website contains a picture of the hex code chart, both contain information about PS/2 protocol: https://www.eecg.utoronto.ca/~jayar/ece241_08F/AudioVideoCores/ps2/ps2.html
https://sites.ualberta.ca/~delliott/ece492/appnotes/2015w/G5_PS2_Controller/Appnote%20-%20PS2%20Keyboard%20Interface.pdf


### MAIN DIFFICULTY
One of the largest problems we encountered during this project was the timing between the FPGA clock and the Arduino's clock. While we were able to get the clock speeds extremely close we had problems processing bits each time we attempted to quicken the clocks. To fix this and make the Arduino be 
able to handle bits with greater speed and accuracy, we added our second link (between clkPin and sync).

### IMAGES
![](https://drive.google.com/file/d/1o-xArr6Mb-PaN2KUYdg2t0HyXOHTxF_Q/view?usp=sharing)
![](https://drive.google.com/file/d/19xtv0siCBZXvH-IB1UiERr9N0eWdr88U/view?usp=sharing)

The first image shows the FPGA with the displays we used to test the keyboard input FSM/SPI.
The second image shows the Arduino circuit hooked up to the FPGA. 

### CONCLUSION
This project seems extremely simple and the ideas behind it are. However, with human error and a necessity for all three 
systems to work in cohesion we put in approximately 49 man-hours. At the end of the project, we achieved a better understanding of how all of 
these systems work and a better understanding of how two drastically different concepts can mesh for an overall more efficient result. This wiki is intended to work alongside the README to help users understand how to operate or expand upon our project.