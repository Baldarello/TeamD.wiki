In this section we will download and install the Arduino IDE and we will update the board firmware.
If you have already worked with the Arduino IDE and the Intel Galileo board you can skip this section.

To download the Arduino IDE see this [page](http://www.intel.com/support/galileo/sb/CS-035101.htm) and choose the **1.5.3 version** rather than newest releases, then choose the file for your os (32 or 64-bit).

After Arduino IDE installation we will update the board firmware.
The first step is to connect the board to your computer with a micro USB cable from the **USB Client port**  on the board.
Then open the software and select, in the **Tools** menu, the Serial Port on which the boards is connected (in Windows the port is note as COM**_x_** , in Linux as ttyACM**_x_**) and under the **Tools > Board** menu, make sure Intel ® Galileo is selected.
You are ready to update the board firmware in the **Help** menu and you must select _'Yes'_  in the windows that pops up.

To verify if the procedure is successful you can upload to a board the _"Hello, World"_ sketch that will blink a LED connected to pin 13 of the Intel Galileo board.
To open this sketch go to the **File > Examples > 01.Basics > Blink** and then click the **Upload** button.
After the upload, you should see a green LED blinking on the board. If you don't see this make sure if the Serial Port and Board is still correct or reboot your board with the **Reboot** button and repeat the upload.
You will modify the frequency of blinking LED changing, in the Blink code, the argument (expressed in msec) of 'delay' function and then upload again the sketch to your board.