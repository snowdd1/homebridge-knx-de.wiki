###ContactSensor
Meine Kontaktsensoren an den Fenstern senden eine 1 für "alles gut, geschlossen" und eine 0 für offen. Das hat mir mein Elektriker vor vielen Jahren so eingerichtet, und obwohl ich mich oft darüber geärgert habe, habe ich es auch nicht über mich gebracht das zu ändern. Apple hat auch gedacht, das müsste anders herum sein, und entsprechend muss ich 0 und 1 vertauschen.  

Normalerweise könnte man bei binären Objekten ja das Schlüsselwort `"Reverse":true` setzen, aber bei Apples KontaktSensor geht das nicht, denn der Wert ist keine Boole'sche Variable, sondern ein UINT8 (0..255) mit den erlaubten Ausprägungen 0 und 1. Doof? Ja.  

Daher dieser Handler der nichts anderes macht als die 0 und 1 zu vertauschen. Ist glücklicherweise auch schnell programmiert gewesen, siehe [hier](https://github.com/snowdd1/homebridge-knx/blob/master/lib/addins/ContactSensor.js).

###Beispiel
```json
"Services": [{
                    "ServiceType": "ContactSensor",
                    "ServiceName": "Vasistas",
                    "Handler": "ContactSensor",
                    "Characteristics": [
                        {
                            "Type": "ContactSensorState",
                            "Listen": [
                                "5/3/5"
                            ]
                        }
                    ],
                    "KNXReadRequests": [
                        "5/3/5"
                    ],
                    "LocalConstants": {
                        "Reverse": true
                    }
                }]
```