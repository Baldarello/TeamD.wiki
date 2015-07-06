Each Arduino sketch consists of two distinct function: `void setup()` used to initialize variables, pin modes, etc. and `void loop()` loops consecutively on your board.

Moreover a library "Serial" allows communication between Arduino and your computer through a window called "Serial Monitor".

Let's start with the code implementation for our Server board!

Before setup() function we define some global variables:

    byte MAC [] = {...}; // MAC address is on your board
    IPAddress ip(192,168,1,1);
    byte read=0; // to read from Serial Monitor
    const int button = 11; // number of PIN where the button is positionated by adding the appropriate module
    int buttonState = 0;
    int count=0; // it decides if the character to transmit will be a '.' or a '_'

Finally we will create a Server that listens for an incoming connections on the specified port:

     EthernetServer server(60001);

In the **setup()** function we define what is the function of the button and we start Ethernet and Server connections.
With the `Serial.begin(9600);` we set the data rate in bits per seconds (baud) for Serial data transmission.
Finally we print to serial port the Server IP and the IP address of the Ethernet shield obtained by `Ethernet.localIP()`.

    void setup() {
    pinMode(button, INPUT);
    // Open serial communications and wait for port to open:
    Serial.begin(9600);

    // Start of Ethernet and Server connections:
    Ethernet.begin(mac, ip);
    delay(2000);
    server.begin();
    Serial.print("Indirizzo IP Server: ");
    Serial.println(Ethernet.localIP());
    }

Now this is the "main" of our Server side.

    void loop() {
    
     EthernetClient client = server.available(); //check if a client is connected
     if (client) {
     Serial.println("Nuovo client connesso!");`
     boolean currentLineIsBlank = true;
      // Wait the information from the client
     while (client.connected()) {
     if (client.available()) {
     char c=client.read();
     Serial.write(c);
     if (c == '\n' && currentLineIsBlank) {
      //If i want here i can put a answer for the client
     break;
     }
     if (c == '\n') {
      // New line
      currentLineIsBlank = true;
     } 
     else if (c != '\r') {
      //I've got a character
      currentLineIsBlank = false;
     }
     }
     }

With this chunk of code i can check if a client is connected, notify it in the Server console, and if wanted write back something to the Client.

     while(1){ //Here we sent to the Client the information

      buttonState= digitalRead(button);//Button state

     while(buttonState == LOW && conta>=0 && conta <=200){// Loop for find if I send a dot '.' or a line '_'
     conta++;
     buttonState= digitalRead(button);
     }

     if(conta > 2 && conta <=120){
     Serial.print(".");
     client.write("."); //Send to the Client '.'

     conta=0;

     }else
     if(conta>120)
     {
     Serial.print("");
     client.write(""); //Send to the Client '_'

     conta=0;

     } 

Here we generate the dot or the line, according how much time we press the button, and we send it to the Client with `client.write();`

     client.write("0"); //send to the Client that I'm not saying anything

        leggi = Serial.read(); //Check for the manual stop of the connection from the Server side

     switch (leggi){

      case'.':
       delay(1);
     //I close the connection
     client.write("\nIl server ha chiuso la connessione\n");
     client.stop();
     Serial.println("Client disconnesso manualmente!");

      break;

     }
     }

     }
     }

In the last part we can close the connection and send to the Client this state of nothing inasmuch we are waiting some information from the button.