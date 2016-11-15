#SimpleGarageDoor
Sehr einfache Garagentorschaltung, die zwei binäre Schalter bedient, jeweils einen zum Öffnen und einen zum Schließen des Tors. Beide Richtungen starten jeweils bei einer 1, bei einer 0 wird keine Aktion ausgelöst.   
Mein Toröffner hat keinerlei Rückmeldungen oder Endkontakte die über KNX senden, daher gibt es die auch nicht in diesem Handler.

###Beispiel
```json
{
	"ServiceType": "GarageDoorOpener",
	"Handler": "SimpleGarageDoor",
	"ServiceName": "large parking lot",
     "Characteristics": [

        {

            "Type": "TargetDoorState"

        },

        {

            "Type": "CurrentDoorState"

        }

    ],

	"KNXObjects": [{

		"Type": "OpenDoor",

		"Set": ["1/2/1"],

		"Listen": ["1/2/1"],

		"DPT": "DPT1"

	},

	{

		"Type": "CloseDoor",

		"Set": ["1/2/2"],

		"Listen": ["1/2/2"],

		"DPT": "DPT1"

	}

	],

	"LocalConstants": {"TravelTime": 17}

}
```