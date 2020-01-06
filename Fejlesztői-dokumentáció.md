# Az automata fűszerkert fejlesztői dokumentációja
## A feladat
A választott feladat az volt, hogy három növény öntözése és fénykezelése legyen megoldva. Ehhez Arduino Uno mikrokontrollert használtam. A program az arduino következő portjait használja bemenetként:
* const int soilPin1 = _**A1**_;//Initialize a variable for the soil moisture sensor no. 1
* const int soilPin2 = _**A2**_;//Initialize a variable for the soil moisture sensor no. 2
* const int soilPin3 = _**A3**_;//Initialize a variable for the soil moisture sensor no. 3
* const int LightSensorPin = _**A0**_;// Initialize a variable for the light resistor
* const int echoPin = _**10**_;// Initialize a variable for echo pin of the Distance Measuring Ranging Transducer Sensor

Illetve az alábbiakat használja kimenetként:
* const int REDPin = _**3**_;// Initialize a variable for RED pin of the RGB LED
* const int GREENPin = _**2**_;// Initialize a variable for GREEN pin of the RGB LED
* const int BLUEPin = _**4**_;// Initialize a variable for BLUE pin of the RGB LED
* const int buzzerPin = _**11**_;// Initialize a variable for the buzzer
* const int trigPin = _**9**_;// Initialize a variable for the trigger pin of the Distance Measuring Ranging Transducer Sensor
* const int LEDPin = _**8**_;// Initialize a variable for the ON LED
* const int soilPower = _**7**_;//Initialize variable for Soil moisture Power
* const int PumpPin = _**6**_; // Initialize a variable for pump
* const int errorPin = _**5**_; // Initialize pint for error LED
## Környezet
A szoftver egy Arduino Uno-n fut az arduino nyelven amely egy C/C++ alapú programozási nyelv. A fordító egy arduino IDE nevű program, ami egy több-platformos Java nyelven írt fejlesztőkörnyezet.
## A program terve
Egy arduino program alapjáraton két függvényből áll, egy void setup()-ból és egy void main()-ből. Ezektől függeltlenül vannak felvéve globális változóként a pin-definiálások, illetve néhány egyéb globális változó deklarálás. Ezek a változók a következők:
* int soilVal1 = 0; //Initialize value for storing moisture value
* int soilVal2 = 0; //Initialize value for storing moisture value
* int soilVal3 = 0; //Initialize value for storing moisture value 

A három soilVal változók szolgálnak majd a nedvességértékek kiolvasásához. A 0-ás kezdőérték azért kellet, hogy amikor a az arduino a soros porton először kiírja ezen változók értékét, ne memóriaszemét jelenjen meg.
* int soilCooldown=4;//Initialize value for how many "rounds" the moisture sensor wait until getting the sensor data
* int pumpCooldown=5;//Initialize value for how many "rounds" the pump wait until starting to work
* int pumpCounter=10;//Initialize value for how many "rounds" the pump works before turning off

A soilCooldown változó arra kell, hogy hány un. körönként mérje meg a növények földjének nedvességértékét.
A pumpCooldown változó azért kell, hogy ennyi un. kört egy locsolás után várjon.
A pumpCounter változóval szabályozható, hogy hány un. körig tartson egy locsolás.
* long duration;//declare value for the duration of the Distance Measuring Ranging Transducer Sensor
* int distance;//declare value for the distance of the Distance Measuring Ranging Transducer Sensor

Ez a két változó az ultrahangos távolságméréshez kell.
* bool locsol=false;

Logikai érték annak a vizsgálatára, hogy az adott körben kell-e locsolni.
* int counter=0; //Simply a counter for how many "rounds" the loop has been working

Számláló változó, hogy nyomon lehessen követni, hogy hányadik körnél járunk.
* bool stopItNow=true;//Bool value for interrupting the process

Logikai változó arra az esetre, ha meg kell szakítani a folyamatot.

A szoftver loop része logikailag a következő részekből áll:
![loop.png](https://raw.githubusercontent.com/zoldgabor/fuszerkert/master/loopv2.0.png)
A kép [ezen](https://www.draw.io/?lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=loop.drawio#Uhttps%3A%2F%2Fdrive.google.com%2Fuc%3Fid%3D1YvC_tWy0aGjU-ZZ4-uvNeKk_aLw3JWME%26export%3Ddownload) a linken nagyban is megtekinthető.
## Felhasznált eszközök
### Mikrokontroller
* [Arduino Uno Rev 3](https://www.datasheetarchive.com/pdf/download.php?id=cb58ee036f786728c42e17653be19910b08b83&type=P&term=arduino%2520uno)
### Szenzorok
* [Soil Moisture Sensor](https://www.jaycar.com.au/medias/sys_master/images/9309802266654/XC4604-arduino-compatible-soil-moisture-sensor-moduleImageMain-515.jpg)
* [Ultrasonic distance sensor](https://cdn.sparkfun.com/datasheets/Sensors/Proximity/HCSR04.pdf)
* [Light sensor](https://github.com/zoldgabor/fuszerkert/blob/master/fenyszenzor.png)
* *  [Light resistor](https://www.hestore.hu/prod_10036399.html)
### Egyéb board-ok
* [4 elemes relé modul](https://www.banggood.com/5V-4-Channel-Relay-Module-For-Arduino-PIC-ARM-DSP-AVR-MSP430-Blue-p-87987.html?rmmds=buy&cur_warehouse=CN)
### Egyéb eszközök
* [10 K OHM ellenállás](https://www.hestore.hu/prod_10025878.html)
* [1 K OHM ellenállás](https://www.hestore.hu/prod_10025866.html)
* [220 OHM ellenállás](https://www.hestore.hu/prod_10026003.html)
* [1*0,35-ös kábel több féle színben](https://www.hestore.hu/prod_10034976.html)
* Ledek több féle színben és méretben
## Teszteredmények
A tesztek eredményeit, illetve a projekttel kapcsolatos néhány képet [ezen](https://github.com/zoldgabor/fuszerkert/issues) a linken lehet elérni.