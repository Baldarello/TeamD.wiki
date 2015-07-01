Welcome to the TeamD wiki!
Hi everyone, today we are here to show our project made on a Intel Galileo board.
Our project is a Open Source Arduino sketch, it makes possible the communication between two Galileo boards through the Ethernet port and with the C/S architecture. One board is used as Client and the other one works as Server.
We will create two new modules for ours boards, one with a Button and a LED for the Server and one with a Buzzer for the Client.
The process that concern our project is simple, afert connect the Client board to the Server board we have got a univocal data stream from Server to Client. 

On the Server board we transform the analog signal, from the Button, into a digital signal. Then the Server board will start the process for transfer the information through the Ethernet port to the Client board. The Server side is done.
When the Client board will recieve the information
