An Arduino nano does not have the capacity to be connected to a ps/2 keyboard easily and process how its data is being sent. An FPGA however has the ability to quickly manipulate exact bits via an SPI we designed to send easy-to-understand signals to the Arduino which can be processed by a second SPI. Using the FPGA to interface between the keyboard and Arduino better demonstrates how the bits are actually processed between the time a button on the keyboard is pressed and the Arduino reads and processes the bits it is sent before acting on them. In our case, the Arduino uses the bits to control the degree a 9g servo is set to. 

Between the Arduino and FPGA, multiple bits are exchanged through 2 digital pins on the Arduino and 2 GPIO pins on the FPGA. These pins 
are voltage regulated via two 4N35 optocouplers and 10K resistors. One of these links is a bit used to tell the Arduino a new bit has been 
sent and can be read. The GPIO pin for this is called "sync" and the digital pin on the Arduino is labeled clkPin. The other link is used to 
send each bit sequence. The sequences are comprised of 13 bits. the first four sent will always be 1 so the Arduino knows it can start 
reading. The next 10 are comprised of a bit which is redundant 1 bit which sets the hundreds place of the position variable and then two 4 bit sequences which determine the tens and one's place.

The process of handling bits from the ps/2 board is handled by the Quartus PS/2 IP. The IP breaks down the data pin into ASCII which we 
then parse for the keys we want to function in each piece of our FSM.

One of the largest problems this project has is the timing between the FPGA clock and the Arduino's clock. While we were able to get the 
clock speeds extremely close we had problems processing bits occasionally if the clock speed was too fast. To fix this and make the Arduino be 
able to handle bits faster and with accuracy, we added our separate link between clkPin and sync.

In conclusion, this project seems extremely simple and the ideas behind it are. However with human error and a necessity for all three 
systems to work in cohesion we put in approximately 49 man-hours. At the end of the project, we achieved a better understanding of how all of 
these systems work and a better understanding of how two drastically different concepts can mesh for an overall more efficient result.
