Auf dieser Seite sind alle Hardware-Komponenten aufgelistet und erklärt, die wir für das Fahrzeug verwendet haben.



##### Chassis

<img src="./uploads/plattform.jpg" width="240" height="137">

Als Chassis verwenden wir die abgebildete 3-rädrige Omniwheel-Plattform, die uns von den Dozenten bereitgestellt wurde. Sie bietet durch die vielen Schlitze/Löcher viele Befestigungspunkte für die anderen Komponenten.

***

##### Motoren/Getriebe/Räder
<img src="./uploads/motor.jpg" width="250" height="140">

Das Fahrzeugs verfügt an jeder der 3 Ecken über jeweils einen 12-Volt Gleichstrom Elektromotor. Diese haben zwar einen Typenaufkleber mit der Kennung "16009 12V DC Motor", durch Recherche konnten wir jedoch keine weiteren Spezifikationen in Erfahrung bringen. 

Die Motoren treiben jeweils ein Getriebe an, die über eine Übersetzung von 1:78 verfügen. 

An die Getriebe ist jeweils ein Omniwheel angeschlossen. Omniwheels haben die Eigenschaft, dass sie sich neben der normalen Laufrichtung eines Rades acuh senkrecht dazu bewegen können. Dies wird durch mehrere Rollen ermöglicht, die senkrecht zur eigentlichen Laufrichtung gelagert sind.

An den Motoren hängen hinten zudem noch jeweils zwei Lichtschranken, die jeweils durch einen Rotor beeinflusst werden können, welcher auf der Achse des Motors sitzt. Die Drehzahl des Rotors entspricht also der des Motors und ist nicht übersetzt. Pro Umdrehung des Motors gibt jede der Lichtschranken einen Impuls aus. Für unsere Umsetzung genügt uns jedoch nur die Information jeweils einer Lichtschranke, weshalb wir die andere nicht mit dem Mikrocontroller verbinden. 

---

###### Stromversorgung
<img src="./uploads/akku.jpg" width="560" height="140">

Zur Stromversorgung des Fahrzuegs kommt ein 2400 mAh 3S Lithium-Polymer Akku zum Einsatz. Bei diesem ist darauf zu achten, dass er mit einem geigneten Ladegerät geladen wird, welches über den zusätzlichen Stecker des Akkus balancingfähig ist und so alle 3 Zellen auf die gleiche Spannung bringen kann. 

Der Akku kann mit Hilfe eines Miniaturschalters vom Rest des Systems getrennt werden. Wir nutzen ihn also, um das Fahrzeug komplett auszuschalten.

---

##### Steuerung

<img src="./uploads/board_alt.jpg" width="150" height="150">
<img src="./uploads/board_neu.jpg" width="150" height="150">
<img src="./uploads/l298n.jpg" width="150" height="150">

Zur Steuerung des Systemablaufs soll ein Mikrocontroller der STM32-Familie zum Einsatz kommen. Das uns zur Verfügung gestellte STM32-Discovery-Board ist leider im Verlauf des Projekts kaputt gegangen, weshalb wir es durch ein Nucleo-G070RB Entwicklungsboard ersetzt haben. Beide verfügen über ausreichend GPIO-Pins, sowie Timer-Channel für unsere Anforderungen. 
Das neue Board hat den Vorteil, dass bei diesem eine USART Schnittstelle mit dem ST-Link verbunden ist. Dies ermöglicht einfaches Debugging über USB. Beim alten Board mussten wir auf einen zusätzlichen USART zu USB Wandler zurückgreifen, um unsere Sensordaten am Computer auszulesen. Beide Boards können mit einer externen 5V Spannungsquelle versorgt werden. 

Zur Ansteuerung der Gleichstrommotoren verwenden wir L298N-H-Brücken. Diese ermöglichen ein einfaches Ändern der Drehrichtung der Motoren, sowie die Regelung der Drehzahl über ein eingespeistes PWM-Signal. Die von uns verwendete Platine mit der H-Brücke verfügt zudem über einen Spannungsregler, der zusätzlich 5V bereitstellt. Diesen nutzen wir, um alle anderen Komponenten mit 5V zu versorgen, während die Motoren mit 12V versorgt werden. Da mit jedem Motor-Controller nur zwei Motoren angeschlossen werden können, benötigen wir davon zwei Stück.

---

##### Entfernugngsmessung
<img src="./uploads/hcsr04.jpg" width="249" height="139">

Zur Entfernungsmessung in jeder der 3 von uns vorgesehenen Farhtrichtungen kommt jeweils ein HC-Sr04 Ultraschallsensor zum Einsatz. Diese geben nach einem eingegebenen Trigger Signal die Entfernung zum nächsten Objekt analog mittels eines Pulses aus. Dieser kann gemessen werden und dann softwareseitig in eine Entfernung umgerechnet werden. Die Entfernungsmessung erfolgt mit Ultraschall. Die Sensoren benötigen eine Spannung von 5 Volt. Der Winkel, in dem eine Entfernungsmessung zuverlässig funktioniert, beträgt etwa 20 grad. 

---

##### Halterung

<img src="./uploads/halterung.jpg" width="228" height="200">

Um das Entwicklungsboard auf dem Chassis zu befestigen, haben wir eine Halterung entworfen und anschließend 3D gedruckt. 

##### LED

Zum Anzeigen des Zustands verwenden wir eine WS2812-LED, die es uns ermöglicht, mehrere Farben dazustellen und dabei nur einen Timer-Pin zu verwenden.