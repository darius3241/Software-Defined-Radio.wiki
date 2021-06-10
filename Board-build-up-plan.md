**Board Bring Up Plan**:

_While we waited  for our PCB to Arrive_

* Double check noise calculations
* Ensure LTspice simulation results work 
* Inspect schematic again for anything that may a concern
* Generate interactive bill of materials (BOM)
* Order surface mount and through hole components
* Install SDR software on computer and ensure proper operation
* Test with known working input before testing with our radio as input
* Configure SDR software
* Flash software to Arduino
* Test Arduino communication and interfacing with desktop SDR software
* Write/revise software for Arduino to be used on our SDR board
* Create software to control the si5351a module for our mixer
** Develop incrementally performing subtests along the way
*Choose inductor cores
*Calculate inductor windings
•	Wind inductors

_After PCB arrives_

* Jumper out BPF
* Test circuit with a signal generator 
* Test to make sure it is better on 4.3V rather than 5V
* Test for ground loop noise for each portion of the circuit with ground loop jumpers for each different setup/use case
*Antenna, signal generator, different computers, especially one not plugged in vs. one plugged in. etc.
* Inspect PCB for errors
* Refer to BOM and place surface mount components
* Solder on through hole components
* Inspect soldering and ensure solid connections

* Carefully look over the board after it’s built with the microscope looking for solder bridges, or cold solder joints
*Repair anything that needs repairs

* Monitor the current when we first plug it into power (USB)
* Use Dr. Frohne’s little meter that goes between the USB port and the radio for that
* If drawing too much current the IR camera can be very useful to figure out what portion of the circuit might be doing that

* Test PCB circuit in sections using test points to ensure expected functionality and safe operation
* Make sure power and ground are not shorted
* Make sure power smoother is functioning as expected using proper test points
* Ensure proper 3.3V—5V voltage converter operation using respective test points
* Verify all voltages using respective test points
* Make sure all 3.3V portions of the circuit are running on about 3.3V
* Make sure all 4.3V portions of the circuit are running on about 4.3V
* Make sure all 5V portions of the circuit are running on about 5V
	
* Test si5351a module and mixer
* Ensure we are getting the expected frequencies and clock rates from module and that they are in quadrature
* Ensure we are getting the expected I_0 and I_180, Q_90 and Q_270 signals entering the op amps using the respective test points
* Ensure we are getting the expected final I and Q signals coming out of the op amps
* Check operation of bandpass filter using FIL_IN and FIL_OUT test points
* Make sure voltage bias offset at the end of the bandpass filter provides a 2.15V offset
* Make sure final output does not exceed limits of our sound card – make sure DC blocking capacitors are functioning properly
* Test full PCB circuit and operation!
* Connect antenna, launch desktop SDR software, connect soundcard, tune to a station, and listen away with a smile of accomplishment! (hopefully)
