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


