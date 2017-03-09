## Was sind Add-Ins
Add-ins sollen zwischen der Apple-Welt und unseren KNX-Geräten vermitteln, wenn die EIgenschaften sich nicht 100% direkt zuordnen lassen.  
Add-ins sollen mit einem reduzierten Satz an Java-Script-Funktionen/Routinen auskommen, dafür steht eine kleine API (Programmierschnittstelle) bereit.  

Wer selber Add-Ins programmieren möchte, sollte sich die folgende Doku ansehen: [englische Handler-Doku](https://github.com/snowdd1/homebridge-knx/blob/master/handler-add-in.md)  

## Liste und Links zu den Seiten der verfügbaren Addins
###Samples
* [DummyHandler](https://github.com/snowdd1/homebridge-knx/blob/master/lib/addins/DummyHandler.js) - Nur das Framework, tut nichts ausser ins Log zu schreiben. 
* [MonoStableMultivibrator/ Mono-stabile Kippschaltung](https://github.com/snowdd1/homebridge-knx/blob/master/lib/addins/MonoStableMultivibrator.js) zeigt die Verwendung eines Timer um in HomeKit einen Schalter nach Zeit wieder zurückzustellen.  

### Funktionale Add-ins  

* [ContactSensor](https://github.com/snowdd1/homebridge-knx-de/wiki/Handler:-ContactSensor) - Handler um Kontaktsensoren, die als Schließer konfiguriert sind, abzubilden. (1 geschlossen, 0 offen). Falls Eure Fensterkontakte 0 für geschlossen senden, braucht ihr keinen `Handler` anzugeben! 
* [GiraAwningActuator](https://github.com/snowdd1/homebridge-knx-de/wiki/Handler:-GiraAwningActuator) - Gira Jalousie/Markise-Aktor als Markisensteuerung [(Code)](https://github.com/snowdd1/homebridge-knx/blob/master/lib/addins/GiraAwningActuator.js)
* [GiraJalousieActuator](https://github.com/snowdd1/homebridge-knx-de/wiki/Handler:-GiraJalousieActuator) - Gira Jalousie/Markise für Rolladensteuerung.
* [Misc2000GarageDoorOpener](https://github.com/snowdd1/homebridge-knx-de/wiki/Handler:-Misc2000GarageDoorOpener) - Garagentoröffner, *danke an [Michael](https://github.com/misc2000)*  
* [SimpleGarageDoor](https://github.com/snowdd1/homebridge-knx-de/wiki/Handler:-SimpleGarageDoor) - Garagentoröffner
* [WindowCoveringTilt](https://github.com/snowdd1/homebridge-knx-de/wiki/Handler:-WindowCoveringTilt) - Jalousiesteuerung mit Lamellenwinkelsteuerung. *Dank an [giase82](https://github.com/giase82)*  
* [OneWaySwitch](https://github.com/snowdd1/homebridge-knx-de/wiki/Handler:-OneWaySwitch) - Switch oder Lightbulb-Handler der nur in eine Richtung schaltet und danach in HomeKit zurückschwingt ohne (noch) ein Telegramm zu senden.
* [RGBLight](https://github.com/snowdd1/homebridge-knx-de/wiki/Handler:-RGBLight) - Erweiterung für den ServiceType Lightbulb um eine RGB-Lichtquelle zu steuern.  Funktioniert derzeit nur mit RGB-Treibern, die 3*DPT5 für die Farben brauchen.

### Experimentelle Add-ins
* leere Liste 
