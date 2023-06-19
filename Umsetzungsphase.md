## Anlegen des Projekts 

Zur Erzeugung des Grundgerüsts haben wir STM-32-CubeMX benutzt. Dieses erleichtert die Arbeit massiv, da man die Parameter der benötigten Hardware alle in einer graphischen Benutzeroberfläche einstellen kann. Daraufhin wird ein Verzeichnis mit allen notwendigen Quellcodedateien angelegt. Darin werden alle Hardware-Intialisierungsfunktionen mit den in der GUI ausgewählten Parametern angelegt. Interrupt-Handler-Funktionen werden ebenfalls angelegt und müssen nur noch befüllt werden. Zudem wird ein makefile erzeugt. 
Dies alles geschieht unter Verwendung der STM32-Hardware-Abstraction-Layer, auf die wir auch in anderen Funktionen zurückgegriffen haben. 

## Repository  und dessen Struktur

Im Root Verzeichnis des Repositorys befinden sich drei Ordner. Ein Ordner enthält zwei Testprojekte. Eines dient dem Auslesen eines HC-SR04 Ultraschallsensors, das andere dem erzeugen eines PWM-Signals für die Motorcontroller. 
Im Root-Verzeichnis befinden sich des Weiteren ein Ordner mit dem Namen omnipong_3d, welcher ein früheres Stadium des Projekts für das "alte", leider defekte Board enthält, sowie den Ordner Omnipong-3D-Nucleo-G070RB, in dem das Hauptprojekt für das neue Board zu finden ist. Auf letzteres beziehen sich auch die folgenden Punkte. 

### Bewegungsfunktionen

Alle Funktionen, die die Bewegung des Fahrzeugs betreffen, befinden sich in der Datei move.c sowie dem zugehörigen header. Hier finden sich Funktionen zur Steuerung der Drehrichtung, der Geschwindigkeit des Fahrzeugs, sowie zum anpassen des PWM-Signals an die Drehzahl der Räder. 
Die wichtigste Funktion, die sämtliche Funktionen des Fahrzeugs steuert befindet sich ebenfalls hier. 


### Figurenfahrmodus

In der Datei shape.c mit zugehörigem Header findet sich die Funktion, die bei Aufruf jeweils den nächsten Schritt zum Abfahren eines Quadrats einleitet. 



### Auslesung der Sensoren

In der sensors.c sowie dem zugehörigen header sensors.h sind die Funktionen im Zusammenhang mit den Sensoren deklariert und definiert. Hier findet sich zum Beispiel die Funktion, die aus den Signalen der Ultraschallsensoren Entfernungen berechnet. Des Weiteren befinden sich hier Funktionen, um Sensorinformationen über die USART Schnittstelle auszugeben, die Funktion die beim Drücken des Buttons ausgeführt wird, eine Funktion, die bei drohender Kollision das Fahrzeug stoppt, sowie zwei Pseudozufallsfunktionen, die genutzt werden, um das Fahrzeug um einen zufälligen Winkel in einer zufälligen Richtung zu drehen. 


### Erzeugung des WS2812-Signals

Die Funktionen für die Ansteuerung der LED sind in der ws2812.c sowie der ws2812.h deklaritert und definiert. Die Idee der Erzeugung des Signals für die LED nach dem WS2812-Protokoll unter der Nutzung des DMA-Controolers ist [dieser](https://controllerstech.com/interface-ws2812-with-stm32/) Anleitung gefolgt. Das Signal wird dabei etwas unorthodox über einen Timer erzeugt. Da die Datenrate des Signals sehr hoch ist, und das Compare Register des Timers permanent entsprechend schnell neu beschrieben werden muss, wird dabei auf den DMA-Controller zurückgegriffen, um den Prozessor zu entlasten. 



## Beschreinbung des Systems


### Messung der Entfernung

Die Ultraschallsensoren werden permanent im Hintergrund ausgelesen. Eine Messung findet für jeden der Sensoren 20 mal pro Sekunde statt. Die gesamte Messung läuft über den Timer 1, sowie die zugehörigen Capture-Interrupts, der aufgerufene Handler berechnet die Entfernung aus den von den Sensoren ausgegebenen Pulslängen und schreibt sie in eine globale Variable. 


### Anpassung der Drehzahl

Die Lichtschranken triggern jeweils einen Interrupt, der eine dem jeweiligen Rad zugehörige Zähler Variable inkrementiert. 

Ein Timer interrupt ruft jede 10-tel Sekunde die adjust_pwm() Funktion auf, die prüft, ob die Anzahl der gezählten Flanken an dem entsprechenden Rad, mit der übereinstimmt, die bei der aktuell gesetzten Geschiwndigkeit vorliegen müssten. Ist die Anzahl der Flanken niedriger, als der ideal wird, so wird der duty cycle des jeweiligen dem zu langsamen Rad zugehörigen PWM-Signals erhöht. Ist die Anzahl zu hoch, so wird der Duty-Cycle verringert. Nach diesem Justierungsvorgang werden die Flankenzähler zurückgesetzt, damit nach Ablauf der nächsten 10-tel Sekunde dieser Anpassvorgang erneut durchgeführt werden kann. 



### Beschreibung der Steuerung

Die Steuerung des Fahrzeugs erfolgt über eine Funktion, die zyklisch von einem Timer Interrupt gestartet wird. Diese überprüft verschiedene Statusvariablen und leitet davon abhängig verschiedene Vorgänge ein.
Konkrete Beweungsschritte (wie zum Beispiel eine Drehung, oder das zurücklegen einer geradlinigen Strecke) werden dadurch realisiert, dass alle anderen Funktionen bis zum Ablauf einer Warte-Variable gesperrt werden. Dieser Wartevariable wird jede 10-tel Sekund dekrementiert. 