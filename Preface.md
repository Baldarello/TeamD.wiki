Welcome to the TeamD wiki!

Hi everyone, today we are here to show our project made on a Intel Galileo board.
Our project is a Open Source Arduino sketch, it makes possible the communication between two Galileo boards through the Ethernet port, with a switch Ethernet and the C/S architecture.

One board is used as Client and the other one works as Server.

We will create two new modules for ours boards, one with a Button and a LED for the Server and one with a Buzzer for the Client.
![Boards](http://puu.sh/iRkUe/634695f313.jpg)
![All stuff](http://puu.sh/iRkW1/faba5767b0.jpg)
![Setup](http://puu.sh/iRlLZ/3a8c9c9ff8.jpg)
The process that concern our project is simple, after connected the Client board to the Server board we have got a univocal data stream from Server to Client through the Ethernet port, the analog signal, from the Button, will be convert into a digital signal by the Server board and sended to the Client. Here a buzzer will notify the correct received signal and then a coder will change the digital signal obtained into the correct letter like morse code.


Video:
[![ScreenShot](http://puu.sh/iVrgn/8e8fe31893.jpg)](https://www.youtube.com/watch?v=hg0yeDpxjBw)

**## MORSE CODE**

What about the Morse Code?
It is a method of transmitting text information as a series of on-off tones, lights, or clicks that can be directly understood by a skilled listener or observer without special equipment. 
It means that you can use anything as trasmitter, for example a flashlight, smoke, or your head against the wall (no, don't try it please).

You just need coordination while trasmitting the message, indeed each character (letter or numeral) is represented by a unique sequence of dots and dashes. The duration of a dash is three times the duration of a dot. Each dot or dash is followed by a short silence, equal to the dot duration. 
So if you get distracted while listening/trasmitting the signal you are screwed!

![](http://www.wrvmuseum.org/morsecode/images/International_Morse_Code.png)


Its use started in the middle of the 1800 with the development of the electrical telegraph system.
In the 1890s, Morse code began to be used  for early radio communication, but its fame rapidly spread over battlefields of WW1 and WW2.

In particular, long-range ship-to-ship communication was by radio telegraphy, using encrypted messages, because the voice radio systems on ships then were quite limited in both their range and their security. 

Of course on the 21h century the morse code isn't as useful as on the past: the birth of the Internet and fast communication turned this old method obsolete, but the basic is still taught for educational purpose at school and especially in military training.



![](https://upload.wikimedia.org/wikipedia/commons/8/8d/Seaman_send_Morse_code_signals.jpg)







