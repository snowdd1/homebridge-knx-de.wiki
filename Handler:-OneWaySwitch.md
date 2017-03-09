###OneWaySwitch  
Um eine Gruppenaddresse wie "Licht zentral aus" sinnvoll anzusteuern, braucht man einen Schalter, der nur bei einer Richtung ein Telegramm sendet, nämlich ein "Aus".  
Da das in HomeKit nicht vorgesehen habe, hier eine kleine eigene Routine die genau so etwas übernimmt.

#### Parameter
Zentrale Adresse: `"Set": ["0/0/1"]`  
Telegramminhalt: `"SwitchSends": 0`


###Beispiel
```json
"Services": [{
	"ServiceType": "Switch",
	"Handler": "OneWaySwitch",
	"ServiceName": "Zentral Aus",
	"Characteristics": [
		{
			"Type": "On",
			"Set": [
				"0/0/1"
			]
		}
	],
	"LocalConstants": {
		"SwitchSends": 0
	}
}]
```