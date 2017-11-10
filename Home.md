# RobotBartje


Wij zijn 2 studenten van de KU Leuven en kregen als opdracht voor onze bachelorproef om een Robot, genaamd RobotBartje, te ontwerpen die in een zo kort mogelijke tijd een parcours kan afleggen die nog niet op voorhand voor handen is. De Robot moet dus werken voor alle verschillende soorten circuits die er ons zullen aangereikt worden. Het project moet het mogelijk maken dat een wagentje zichzelf bestuurt met behulp van een Arduino. De Arduino zal via Bluetooth communiceren met een RaspberryPi die op zijn beurt zal communiceren met een een databank waarin de waarden van de alle robotprojecten zullen opgeslagen worden. Deze informatie wordt vervolgens afgebeeld op een Dashboard waarop we de tussenstanden en de tijden kunnen bekijken.


Bij de uitwerking van deze opdracht maken we gebruik van de ATMEGA328p Chip. Dit is dezelfde chip die zich bevindt in de Arduino UNO. We gaan met de Arduino ons project conceptueel uitwerken en optimaliseren. Later zullen we zelf onze printplaat ontwikkelen en de geschreven software uploaden op deze Chip. Deze printplaat zal voorzien worden van de nodige aansluitingen voor IO en zal ook plaats bieden aan de L298 dat een motor driver controller is voor de 2 DC-motoren dat we aansturen.


Het parcours bestaat uit een zwarte baan die aan beide zijden omlijnd is met een witte lijn. Alsook is de weg voorzien van een witte stippellijn in het midden. Het parcours is 2 wagentjes breed en is gemaakt uit een een rubberen mat. Op het circuit zijn er RFID-tags aangebracht dat de checkpoints voorstellen. Op deze punten zal het wagentje informatie over zijn toestand doorsturen via Bluetooth naar de Raspberry Pi die dit vervolgens zal overbrengen aan de databank.

We zullen trachten deze opdracht te optimaliseren en een zo snel mogelijke tijd neer te zetten gebruik makend van zo efficiënt mogelijke code.


Na even brainstormen hebben we reeds volgende ideeën/plannen:

-	4 infraroodsensors (€2 /stuk) vooraan, 2 kort bij elkaar in het midden. Zodanig gepositioneerd dat de stippellijn    zich in het midden        tussen de 2 sensors bevindt. En de andere twee, aan de uiterste hoeken. Achteraan nog een infraroodsensor met groter bereik om een idee te hebben van de oriëntatie tov. de stippellijn.
-	Wat zullen we als de voorkant gebruiken:
1)	1 wieltje vooraan, twee (gemotoriseerde) achteraan: voordeel: lichte snelheidsverschillen hebben een groot effect op de richting van de wagen (kan ook nadeel zijn).
2)	2 gemotoriseerde wielen vooraan, aanpassingen in de snelheid van de wielen heeft minder effect, meer gecontroleerd. Nadeel: overcorrectie.
-	Mogelijkheden voor extra oriëntatie: gyroscoop of accelerometer (vb MPU6050 €1)
Nadeel gyroscoop: beginpositie is cruciaal.
-	Idee is om de stippellijn als referentielijn te gebruiken, dus als ideale lijn om te volgen.
-	Misschien de infraroodstralen ‘begeleiden’ door een behuizing zodat er geen ander licht de signalen kan beïnvloeden. Dit dan 3D printen.
-	Banden meer grip geven en eventueel andere wielen gebruiken (bv. elastiek rond de banden doen).
-	Als de race wordt gehouden met meerdere wagens tegelijk op het parcours: ultrasone afstandssensor (HC-SR04 €1). Misschien de HC-SR04 laten bewegen (soort radar) om zo groter controle bereik te hebben.
-	LED’s voorzien als visuele ondersteuning bv. Bij elke checkpoint oplichten in ander kleur, oplichten wanneer data verstuurd is,… Gebruik maken van RGB LEDs die gebruik maken van I²C? SPI?
-	Speaker implementeren met geluidseffecten.
-	Behuizing 3D printen voor de batterij.
-	Mbv accelerometer de snelheid bekijken? (Alterantief: principe fietscomputer, element aan wiel hangen en zo kijken naar de snelheid van een toer van het wieltje).
-	Om aantal gebruikte pinnen te beperken, gebruik maken van I²C, SPI,..
