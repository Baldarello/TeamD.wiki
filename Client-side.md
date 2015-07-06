Each Arduino sketch consists of two distinct function: void setup() used to initialize variables, pin modes, etc. and void loop() loops consecutively on your board.

Moreover a library "Serial" allows communication between Arduino and your computer through a window called "Serial Monitor".

Let's start with the code implementation for our Client board!
Before setup() function we define some global variables:

    byte MAC [] = {...}; // MAC address is on your board
    IPAddress server(192,168,100,100); 
    IPAddress ip(192,168,100,101); 
    int led=13; //pin where the led is positionated by adding the appropriate module
    int i=0; //counter for know how many '.' or '_',for the same character, the client recieved
    int contaspazio=0; //counter for know the deadtime without new information from server
    char dec[]="%%%%"; //Array for store the characters
    boolean vuoto=true; //check used for know if dec is empty
    char lettera; //Temp-Character for the converted char
    int buzzer =9;//pin where the buzzer is positionated by adding the appropriate module

Now we need to create a client:

    EthernetClient client; 

Well, let's go with the `setup()`:

    void setup() {
    pinMode(buzzer,OUTPUT);

      Serial.begin(9600); Open serial communications and wait for port to open:
  
       pinMode(led,OUTPUT); //led for check if '.' or '_'


     Ethernet.begin(mac,ip) ;  
      // Start of Ethernet and Server connections:
      delay(1000);
      Serial.println("Connessione in corso...");

      //If the connectio starts
      if (client.connect(server, 60001)) {
        Serial.println("Connesso!");
        //The client is ready 
        client.println("Client pronto!");
        client.println();
      } 
      else {
        //If the connection failed
        Serial.println("Connessione fallita!");
      }
    }

The `loop()`:

   void loop()
   {

     while (client.available()) {
       char c = client.read();
    
      if(c!='.' && c!='_' && c!='0'){ Serial.print(c);} //I'll write on the console all the communication from Server, but not '.' or '_' or '0'
    
    
       /*Prendo il carattere ricevuto dal server e lo identifico!*/
       switch(c){
      
       case '.':
       digitalWrite(led,HIGH);
       delay(300);
       digitalWrite(led,LOW);
       tone(buzzer,1000,30);
       contaspazio=0;
       dec[i]='.';
       i++;
    
     break;
    case '_':
       digitalWrite(led,HIGH);
       delay(500);
       digitalWrite(led,LOW);
       tone(buzzer,1000,80);
       contaspazio=0;
       dec[i]='_';
       i++;
    
     break;
     case '0':contaspazio++;
      break;
      }
  
     if (contaspazio>=700){
    
        contaspazio=0;
        lettera=decoder(dec);
    
        for(int b=0;b<=i;b++){
          if(dec[b]=='%' && vuoto)
          { vuoto=true;}
          else
          {vuoto=false;}
        }
     
        if(!vuoto){
           if(lettera!='?')
           { Serial.print(lettera);}
           else{tone(buzzer,200,500);}
        
          for(int n=0;n<=i;n++)
          {dec[n]='%';}
          i=0;
          vuoto=true;
        }
     }

     }

     // If I'm not connected with the server 
     if (!client.connected()) {
       Serial.println();
       Serial.println("Disconnesso.");
       client.stop();
       // loop for not start over
       for(;;)
         ;
     }
      }

The last function, the `decoder()` usefull for convert from dot '.' or line '_' into characters:

     char decoder(char* s){
     switch (i) // i =Length of the morse character I've digited
     {
     case 1:
     if (s[0]=='.')
     return 'e';
     if (s[0]=='_')
     return 't';
     break;         
     case 2:
     if (s[0]=='.' && s[1]=='_')
     return 'a';
     if (s[0]=='.' && s[1]=='.')
     return 'i';
     if (s[0]=='_' && s[1]=='.')
     return 'n';
     break;
     case 3:
     if (s[0]=='_' && s[1]=='_' && s[2]=='.')
     return 'g';
     if (s[0]=='_' && s[1]=='.' && s[2]=='_')
     return 'k';
     if (s[0]=='_' && s[1]=='_' && s[2]=='_')
     return 'o';
     if (s[0]=='.' && s[1]=='.' && s[2]=='.')
     return 's';
     if (s[0]=='.' && s[1]=='.' && s[2]=='_')
     return 'u';                  
     break;
     case 4:
     if (s[0]=='.' && s[1]=='.' && s[2]=='.' && s[3]=='.')
     return 'h';                       
     if(s[0]=='.' && s[1]=='.' && s[2]=='_' && s[3]=='.')                       
     return 'f';                     
     if(s[0]=='.' && s[1]=='_' && s[2]=='_' && s[3]=='_')                       
     return 'j';                      
     if(s[0]=='.' && s[1]=='_' && s[2]=='.' && s[3]=='.')                     
     return 'l';                      
     if (s[0]=='.' && s[1]=='_' && s[2]=='_' && s[3]=='.')     
     return 'p';                      
     if(s[0]=='_' && s[1]=='_' && s[2]=='.' && s[3]=='_')                    
     return 'q';                      
     if(s[0]=='.' && s[1]=='.' && s[2]=='.' && s[3]=='_')                    
     return 'v';                      
     if(s[0]=='_' && s[1]=='.' && s[2]=='.' && s[3]=='_')                    
     return 'x';                
     if(s[0]=='_' && s[1]=='.' && s[2]=='_' && s[3]=='_')                    
     return 'y';                      
     if(s[0]=='_' && s[1]=='_' && s[2]=='.' && s[3]=='.')                    
     return 'z';
     if(s[0]=='_' && s[1]=='_' && s[2]=='_' && s[3]=='_')                    
     return ' ';
     break;
     default :
     return '?';
     }
     return '?';    // can't recognize anything
     }
