# Bill of materials

* Arduino Nano (ATmega328) without the pinheaders soldered on
* A couple of WS2812 LED chips (we use 4 or 6)
* Double Side Prototype PCB 7x9cm
* Tactile button 6x6x6
* Some wire
* Pingpongball
* Filament for your 3D printer

![Materials](https://raw.githubusercontent.com/florianoverkamp/Busylamp/master/media/materials.jpg)

## Cutting the print
In this design we use some prototype PCB with the same size as the Nano. This means cutting up a PCB in to pieces with 7x15 holes. We picked a 7x9cm piece, which can be cut in to 6 functional pieces of PCB for our purpose

![Cutting the PCB](https://raw.githubusercontent.com/florianoverkamp/Busylamp/master/media/pcb-cutup.jpg)

## Soldering pinheaders
Surprise: We're not soldering the pinheaders on the Nano to start with. Instead, we will solder the pinheaders on to the prototype PCB. A nice way to do this is to use push the headers in to a breadboard so they will stay fixated while we solder.

![Pinheaders on the PCB](https://raw.githubusercontent.com/florianoverkamp/Busylamp/master/media/pinheaders.jpg)

## Placing the tactile button
knop plaatsen (vanaf 5e rij van bovenste eilandjes in het midden)

## Soldering the button to Arduino D2
knop naar D2 (tip: zit strak naast elkaar dus niet door de gaatjes, draad niet eerst op maat maar afsnijden na solderen)

## Soldering the button to GND
knop naar GND (draadbrugje zwart naar GND naast D2)

## Soldering the LED chips

## Soldering the LED string to GND
led GND naar andere GND (overkant)

## Soldering the LED string to 5V
led 5V naar 5V

## Soldering the LED string to Arduino D5
led data naar D5

bedrading knop bovenlangs
bedrading leds onderlangs

## Soldering on the Nano
nano ‘zwevend’ solderen

## Upload the sketch
firmware flashen

## \O/
