## Was sind Add-Ins
Add-ins sollen zwischen der Apple-Welt und unseren KNX-Geräten vermitteln, wenn die EIgenschaften sich nicht 100% direkt zuordnen lassen.  
Add-ins sollen mit einem reduzierten Satz an Java-Script-Funktionen/Routinen auskommen, dafür steht eine kleine API (Programmierschnittstelle) bereit, Wer selber Add-Ins programmieren möchte, sollte sich die folgende Doku ansehen: [englische Handler-Doku](https://github.com/snowdd1/homebridge-knx/blob/master/handler-add-in.md)  

## Liste und Links zu den Seiten der verfügbaren Addins
###Samples
* [DummyHandler](https://github.com/snowdd1/homebridge-knx/blob/master/lib/addins/DummyHandler.js) - Nur das Framework, tut nichts ausser ins Log zu schreiben. 
* [MonoStableMultivibrator/ Mono-stabile Kippschaltung](https://github.com/snowdd1/homebridge-knx/blob/master/lib/addins/MonoStableMultivibrator.js) zeigt die Verwendung eines Timer um in HomeKit einen Schalter nach Zeit wieder zurückzustellen.  

### Funktionale Add-ins  
* [GiraAwningActuator](https://github.com/snowdd1/homebridge-knx-de/wiki/Handler:-GiraAwningActuator) - Gira Jalousie/Markise-Aktor als Markisensteuerung [(Code)](https://github.com/snowdd1/homebridge-knx/blob/master/lib/addins/GiraAwningActuator.js)

* [GiraJalousieActuator](https://github.com/snowdd1/homebridge-knx-de/wiki/Handler:-GiraJalousieActuator) - Gira Jalousie/Markise für Rolladensteuerung.

