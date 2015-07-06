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

    void loop() {`
  `//verifico la presenza di un client connesso`
  `EthernetClient client = server.available();`
  `if (client) {`
  `Serial.println("Nuovo client connesso!");`
  `boolean currentLineIsBlank = true;`
  `// Aspetto informazioni dal client`
  `while (client.connected()) {`
  `if (client.available()) {`
  `char c=client.read();`
  `Serial.write(c);`
  `if (c == '\n' && currentLineIsBlank) {`
      `//Qui posso inviare una risposta al client`
  `break;`
    `}`
    `if (c == '\n') {`
      `// Nuova linea`
      `currentLineIsBlank = true;`
    `} `
    `else if (c != '\r') {`
      `//Ho ricevuto un carattere`
      `currentLineIsBlank = false;`
    `}`
   `}`
   `}`