<div style="text-align: justify">

Auf dieser Seite ist die Verschaltung der Komponenten beschrieben. Unten befindet sich der Schaltplan unseres Aufbaus.

#### Spannungsversorgung

Der LiPo-Akku, welcher über einen Miniaturschalter vom Rest des Systems getrennt werden kann, speist die beiden L298N Motorcontroller, die wiederum die Motoren versorgen. 

Einen der 5 Volt Ausgänge der Motorcontroller nutzen wir, um alle anderen Komponenten (Das Microcontroller Board, die Lichtschranken, die LED sowie die Ultraschallsensoren) zu versorgen. 

#### Lichtschranken

Die 3 Lichtschranken werden über das 5V Netz versorgt, und sind jeweils mit einem Pin des Microcontrollers verbunden. Diese sind innerhalb des Microcontrollers auf einen interruptfähigen Timerchannel gemappt. 

#### Ultraschallsensoren

Die 3 Ultraschallsensoren werden über das 5 V Netz versorgt. Die Triggerpins sind über eine verlötetet Stiftleiste alle mit einem einzigen Microcontroller-Pin verbunden, die innerhalb des Microcontrollers auf einen Timerchannel gemappt sind. Die Echo Outputs sind mit einzelnen Pins des Microcontrollers verbunden, welche intern auf interruptfähige Timerchannel gemappt sind.

#### LED

Die LED wird über das 5V Netz versorgt. Der Dateneingangspin ist mit dem Microcontrollerpin verbunden, der auf einnen Timerchannel gemappt ist. 


#### Motorcontroller

Die Motorcontroller verfügen pro Motor zur Steuerung der Drehrichtung jeweils über 2 Input-Pins, sowie zur Drehzahlsteuerung über einen Enable-Pin.

Somit werden bei dem einen Motorcontroller 6 Pins mit dem Microcontroller verbunden, während es beim anderen nur 3 sind. Die Input-Pins werden im Microcontroller auf normale Output-Funktionen gemappt, während die Enable pins auf Timer-Channel gemappt werden, über welche das PWM-Signal bereit gestellt wird. 


#### Taster

Der Taster ist bereits auf dem Board verschaltet, er wurde nur der vollständigkeit halber im Schaltplan eingezeichnet. 

---


<img src="./uploads/schaltplan_neu.jpg">
