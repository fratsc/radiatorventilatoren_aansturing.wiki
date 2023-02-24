Welcome to the radiatorventilatoren_aansturing wiki!

Het project is een aansturing van radiatorventilatoren (pc-ventilatoren op 5V of 12V) middels een esp8266, geconfigureerd met externe input met een temperatuurvoeler op de radiator en output voor 2-pins en 4-pins ventilatoren.
Als optie kan een I2C-poort gebruikt worden voor een externe temperatuur/vochtigheids-sensor.
De gehele schakeling is ontworpen voor gebruik binnen een Home-Assistant systeem.

## ESP8266
Gebruikt wordt een esp8266-12F
### Exe-mode
RST (pin1)     hoog
EN (pin3)      hoog
GPIO0 (pin18)  laag
GPIO2 (pin16)  hoog
GPIO15 (pin10) laag

### Flash-mode
RST (pin1)     hoog
EN (pin3)      hoog
GPIO0 (pin18)  hoog
GPIO2 (pin16)  hoog
GPIO15 (pin10) laag

### Reset
de esp8266 wordt gereset door RST (pin1) via een button naar GND te leiden

###
de instelling voor het opstarten in exe-mode of flash-mode (GPIO0) wordt bepaald door de jumper J1 

## Voeding
het systeem wordt gevoed aan Vin met 5V of 12V, afhankelijk van de werkspanning van de ventilator(en)
de spanningsregelaar LM1117T zorgt voor een werkspanning van 3,3V voor de esp en de spanningsdeler
Vin wordt doorgeleid naar de connectoren van de ventilatoren.
1. GND
2. Vin
3. 3,3V
spanningsvariaties op Vin worden opgevangen door C1 (10µF)
spanningsvariaties op 3,3V output worden opgevangen door C2 (100µF)

## Reset-button
spanningsval bij openen en sluiten wordt opgevangen door C3 (10µF)

## Temperatuursensor
Thermistor NTC (1k) aan GND in een spanningsdeler-formatie met R1 (4K7) aan 3,3V verbonden met ADC (pin2) op de esp

## 2-pins output
Voor ventilatoren zonder eigen toerentalregeling worden aangestuurd via GPIO9 (pin11) via een MOSFET transistor
### MOSFET BS170
drain (1) aan output-pin (+ 5/12 v via fan), gate (2) aan GPIO9 (pin 11), source (3) aan GND.
source en gate verbonden door weerstand (10k) om de gate na spanningsdaling weer te sluiten.
de uitgang voor de radiatorfan is beveiligd voor omgekeerde inductiestromen met een diode (1N4007) - kathode aan positieve zijde.

## 4-pins output
voor ventilatoren met een toerentalregeling is er een 4-pins aansluiting
### aansluitingen
1. GND
2. Vin
3. Tacho - GPIO14 (pin 5)
4. PWM - GPIO12 (pin 6)

## UART
voor het flashen van firmware is er een 3-pins aansluiting
1. GND - naar GND
2. TXD - naar RXD op esp8266
3. RXD - naar TXD op esp8266

## I2C
voor aansluiting van externe sensor met een I2C-protocol is er een 4-pins aansluiting (bijv. AM2320)
1. 3,3V
2. SDA
3. SCL
4. GND



