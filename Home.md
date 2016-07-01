# ParkingSensor
Cisbo parking sensor connected via Arduino Due.

This post describes how to hack into a cisbo parking sensor and connect it to an Arduino Due. The main focus of this post is on understanding the protocol rather than the code... I had come across various links hacking Cisbo parking sensor kits but the protocol was different so we had to figure it out before writing the code... Hopefully through this post and the references you will have sufficient background on how to crack the protocol.

These are some similar sites for hacking cisbo parking sensors...

http://www.underwaterrov.net/hacking-reverse-parking-sensors-with-an-arduino

http://ishankarve.blogspot.co.uk/2011/06/decoding-ultrasonic-parking-sensor.html

http://www.mp3car.com/forum/mp3car-technical-hardware/hardware-development/125211-custom-usb-parking-sensor-interface-formally-pdc-usb/page24



##Stuff used:
#### Cisbo parking sensor kit

![Cisbo Sensor Box](https://github.com/rasikangutkar/ParkingSensor/blob/master/kit.jpg)

After unscrewing..

![After unscrewing..](https://github.com/rasikangutkar/ParkingSensor/blob/master/board.jpg)

####Arduino Due

![Arduino Due..](https://github.com/rasikangutkar/ParkingSensor/blob/master/due.jpg)

Saleae Logic Analyzer

Bread Board

Jumper wires

##Set up to run this version

1. First unscrew the cisbo sensor.
2. Connect the display and connect the data pin of the sensor to an Arduino Digital I/O pin as seen in the picture.
3. Connect the 12V D.C.
4. Run the file "test.ino". Should be similar to the picture below.
5. Finally run the file parkingSensorZoning.ino --- You will get information about the zone for each region.
6. Done!  

##About Protocols

As mentioned before the focus of this post is on cracking the protocol and giving you an idea on what to expect when hacking into your own parking sensor...

### Previous protocols: 

To my understanding the protocol used is different for different cisbo models. The referenced cisbo models outputted the distance of each sensor on the data pin. This protocol works differently.

###Overview of this protocol: 

1. There are two regions made up of two sensors each : A & B make up Region 1 while C & D sensors make up Region 2.

2. The shortest distance of both the regions  from 1-6.9 ft is reported.

3. Each region (1ft - 6.9 ft) is broken down into 8 zones. 

Zone1 - 1-1.6ft   -- 7 LEDs on

Zone2 - 1.7-2.3ft -- 6 LEDs on

Zone3 - 2.4-2.6ft -- 5 LEDs on

Zone4 - 2.7-32ft -- 4 LEDs on

Zone5 - 3.3-3.9ft -- 3 LEDs on

Zone6 - 4-4.6ft -- 2 LEDs on

Zone7 - 4.7-6.6ft -- 1 LED on

Zone8 - 6.7-6.9ft -- 0 LEDs on

Zone0/9 - disconnected sensors/ greater than 6.9 ft

4. Each region outputs the shortest zoned distance within it. 
i.e. to say if Region 1 is considered viz. A and B sensors. If A were to sense 4.5 ft (Zone 6) and B were to sense 1.8ft (Zone2) .. Region 1 will report Zone 2.

-Example Scenario

Sensor A detects 2.5ft

Sensor B detects 4.5ft

Sensor C detects 1.4ft

Sensor D detects 6.5ft

Data outputted: 

(Region 1: Zone 2) (Region 2: Zone 1) (Shortest Distance Integer Part: 1) (Shortest Distance Decimal Part: 4)

##Cracking the protocol

We used the SALEAE logic analyzer to study the information on the data and clock pins.
Using the clock pin as the reference pin we observed the following output: thinner pulses are ones and thicker are zeros.
![](https://github.com/rasikangutkar/ParkingSensor/blob/master/pulseClock8.png)

We observed that the number of leading zeros (thicker pulses) determines a different "data packet".
8 leading zeros related to the zone of sensors C&D
10 leading zeros related to the zone of sensors A&B
12 leading zeros related to the integral part of the shortest of all the 4 sensors.
14 leading zeros related to the decimal part of the shortest distance of all the four sensors.

After the leading zeros for 12 and 14 addresses the numeric data 1-6.9ft is stored.

For address 12:
**0000 0000 0000 1**_001_ 0000 0000 0011  ---> 12 data packet followed by integral 1 

**0000 0000 0000 1**_001_ 1001 1100 1 ---> 12 data packet followed by 2


For address 14:
**0000 0000 0000 001**_0 0_0000 0000 0011 ---> 14 data packet followed by decimal 1

The bold part represents the address.
The italics part represents the starting sequence for the numeric data.

Observing closely we found that the data sequence for 1-9 was same for address 12 & 14 after each one's starting sequence.

1 - 000000000011
2 - 11001110011
3 - 100110011
4 - 0011000011
5 - 11110010
6 - 1111110
7 - 10000000011
8 - 001111111
9 - 0011110011

Thus, by accessing addresses 12 & 14 we can get the exact shortest distance.

For address 8 & 10 the number of 1's after the starting address represented the number of LEDs on in the display. From which the zone can be determined. 

Data Example Scenario:

(**0000 0000 0000 1**_001_ 1001 1100 1) (**0000 0000 0000 001**_00_ 100 1100 11) (**0000 0000 1**000000111111)  (**0000 0000 001** 0000 0000 0000 1111)

Data decoded :  (Shortest Distance Integral Part: 2)(Shortest Distance Decimal Part: 3)(Region 2: Zone 2)(Region 1: Zone 4)



However, the pulses widths were of 1 microsecond (logical 1) and 1.625 microseconds (logical 0), too fast  for the Arduino Due to get hold of. An Arduino Due is able to measure microseconds of 4us accurately.

We then connected only the data pin and observed the results:
Here lows represented the ones seen previously. Lows longer than 7us represented one while any high represented zero.

ie. 1 = low 7us
    0 = high greater than 4us and lesser than 1000us

Instead of having 8/10/12/14 leading zeros we now had half the number of leading zeros i.e. 4/5/6/7.
Making use of measuring the Low pulse widths we were then able to get hold of the same data. To measure the pulse low pulse widths you can run [test.ino](https://github.com/rasikangutkar/ParkingSensor/blob/master/test.ino)

   
   int dataPin = 22;

 
      const int bufferSize =512;

      int data[bufferSize];

    const int repeat = 5;

    long time1=0.0;

    long time2=0.0;


    void setup() {

     pinMode(dataPin,INPUT);
 
    Serial.begin(115200);

     }


    void collectData(){
 
    for(int i = 0 ; i < bufferSize; i++){
  
    time2=micros();
  
     data[i]=pulseIn(dataPin,LOW);
  
     if(time2-time1>1000){
  
       i=i+1;
  
       data[i]=999;
  
       }
  
       time1=time2;
  
     }
  

     }

      void displayData(){
 
    for(int i = 0 ; i < bufferSize; i++){
      
   
    if(data[i]>6){
      
      
  
     Serial.print(data[i]);  
     
   
    Serial.print(" ");
   
      }
   
      if(data[i]>0 && data[i]<6){
      
   
    Serial.print("-1-");  
     
   
    Serial.print(" ");
        
   
        }
   
      }
 
    }

     void loop() {
  
  
     collectData();
  
     displayData();
  
     Serial.println();

      while(1);

     }



#Code

This code concerns itself with finding the approximate distance and not the exact shortest distance of each region. 