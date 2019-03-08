## Intro 
The following page outlines how to pair the FPV transmitter and receiver and then display the video feed. 

## Transmitter and Receiver Tables 
The following tables are pulled from the data sheets provided with the hardware and are placed here as a quick reference. To pair the transmitter and receiver the same frequency must be on both devices. To change the frequency on the transmitter use a combination of pressing and holding the buttons to match the numbers on the LCD screen to the tables below. A more in depth guide can be found at the bottom of the page [here](https://www.firstquadcopter.com/reviews/akk-fx3-5-8-ghz-video-transmitter-review/). **Ensure the Power Level is at least 400 otherwise video feed may be lost in flight**. The receiver values are programmed by also pressing the buttons located on the front and matching the number of beeps to the rows/columns on the table. 

### FPV Transmitter Menu Table

| Btn Press | Description  | Value    | Value     | Value     | Value     | Value     | Value     | Value     | Value     |
| ----------| ------------ | -------- | --------- | --------- | --------- | --------- | --------- | --------- | --------- |
| 1x	      | Channel	     | 1	      | 2	        | 3	        | 4	        | 5	        | 6	        | 7	        | 8	        |
| 2x	      | Band	       | A	      | b	        | E	        | F	        | r         |           |           |           |
| 3x	      | Power Level  | 25  	    | 200  	    | 400  	    | 600  	    |      	    |      	    |      	    |      	    |

### FPV Transmitter Frequency Table

| Channel     | 1         | 2        | 3        | 4        | 5        | 6        | 7        | 8        |           |
| ----------- | --------- | -------- | ---------| -------- | -------- | -------- | -------- | -------- | --------- |
| 1 (Band A)  | 5865	    | 5845	   | 5825	    | 5805	   | 5785	    | 5765	   | 5745	    | 5725	   | MHZ	     |
| 2 (Band B)  | 5733 	    | 5752	   | 5771	    | 5790	   | 5809	    | 5828	   | 5847	    | 5866	   | MHZ	     |
| 3 (Band E)  | 5705	    | 5685	   | 5665	    |~~5645~~	   | 5885	    | 5905	   | ~~5925~~	    | ~~5945~~	   | MHZ	     |
| 4 (Band F)  | 5740	    | 5760	   | 5780	    | 5800	   | 5820	    | 5840	   | 5860	    | 5880	   | MHZ	     |
| 5 (Race)	  | 5658	    | 5695	   | 5732	    | 5769	   | 5806	    | 5843	   | 5880	    | 5917	   | MHZ	     |
|             |           |          |          |          |          |          |          |          |           |  
| Power Level | 25        | 200      | 400      | 600      |          |          |          |          | mW        |  

### FPV Receiver Frequency Table

| Channel / Band    | 1         | 2        | 3        | 4        | 5        | 6        | 7        | 8        |           |
| ----------------- | --------- | -------- | ---------| -------- | -------- | -------- | -------- | -------- | --------- |
| 1                 | 5740	    | 5760	   | 5780	    | 5800	   | 5820	    | 5840	   | 5860	    | 5880	   | IRC/Fs	   |
| 2                 | 5658	    | 5695	   | 5732	    | 5769	   | 5806	    | 5843	   | 5880	    | 5917	   | Race	     |
| 3                 | 5705	    | 5685	   | 5665	    | 5645	   | 5885	    | 5905	   | 5925	    | 5945	   | Band E	   |
| 4                 | 5733 	    | 5752	   | 5771	    | 5790	   | 5809	    | 5828	   | 5847	    | 5866	   | Band B	   |
| 5                 | 5865	    | 5845	   | 5825	    | 5805	   | 5785	    | 5765	   | 5745	    | 5725	   | Band A    |

## Setting Up EzGrabber
1. Navigate to the link located [here](https://www.diamondmm.com/product/diamond-vc500-one-touch-video-capture-edit-stream/)
2. At the bottom of the page click on **Support & Downloads**
3. Download the "SOFTWARE UTILITY/APPLICATION COMPLETE PACKAGE"
4. Unzip the download and run VC500
5. First: Install Driver
6. Second: Install Software (this is the EzGrabber software)

EzGrabber is outdated and the driver often gives issues. You may need to install the driver or software multiple times and restarting the computer sometimes helps. Once everything works one time (you get a good video feed) the program and drivers should not give you any more trouble. If any useful tips or tricks are found for getting the software to work without trouble shooting please let me know so I can add it to this guide. The main manual can be found [here](http://www.derbymagic.com/files/EZGrabber_manual.pdf).

In easy grabber the best results I could get were changing the settings to:
* Video source: Composite
* Video format: NTSC_M

