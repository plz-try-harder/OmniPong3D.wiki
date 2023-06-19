## Definieren der Anwendung<br>
<p>
Obwohl unser Fahrzeug autonome Funktionen erhalten erhalten soll, ist der Hauptakteur immer noch der Nutzer.<br> Denn er schaltet das Fahrzeug ein, wechselt zwischen den geplanten Fahrmodi und schaltet es wieder aus. <br>Diese grundlegende Interaktion ist auf folgender Abbildung dargestellt: 
</p><br>
<img src="./uploads/benutzer.png" width="300" height="400">
<br>
<strong>Anwendungsfallname: Einschalten</strong><br>
• Kurzbeschreibung: Der Nutzer will das Fahrzeug anschalten<br>
<strong>Anwendungsfallname: Fahrmodus ändern</strong><br>
• Kurzbeschreibung: Der Nutzer will den Fahrmodus des Fahrzeugs ändern<br>
<strong>Anwendungsfallname: Ausschalten</strong><br>
• Kurzbeschreibung: Der Nutzer will das Fahrzeug ausschalten<br>

## Logik der Anwendungsfälle<br>
<p> Wichtig ist es ein erfolgreiches Benutzungsszenario zu definieren.<br> Dazu haben wir einen Programmablaufplan der Benutzerinteraktion erstellt.
<br>
<p/>
<img src="./uploads/zustand.png" width="500" height="600"><br>
<p> Dieses Anwendungsszenario lässt sich wie folgt beschreiben:<br><br>
<strong>1.</strong> Der Nutzer schaltet das System durch den Zentralschalter ein.<br> Anschließend 
befindet sich das Fahrzeug im Ruhemodus.<br>
<strong>2.</strong> Der Nutzer drückt einen sich auf dem Fahrzeug befindenen Taster.<br>
<strong>3.</strong> Das Fahrzeug fährt im Figurenfahrmodus, indem es eine vordifinierte Figur in 
Dauerschleife abfährt.<br> Dabei soll es bei jeder Iteration möglichst zu allen 
Punkten der Figur die gleichen Punkten im Raum wie zuvor abfahren.<br>
<strong>4.</strong> Der Nutzer drückt erneut den Taster.<br>
<strong>5.</strong> Das Fahrzeug befindet sich im Ruhemodus.<br>
<strong>6.</strong> Der Nutzer drückt erneut den Taster.<br>
<strong>7.</strong> Der Fahrmodus ändert sich zu Kollisionsvermeidungfahrmodus,<br> bei dem sich 
das Fahrzeug kollisionsfrei fortbewegt.<br> Erkennt es eine Kollisionsgefahr, so 
stoppt es vor dem Hinternis.<br> Das Fahrzeug ändert die Fahrtrichtung und fährt 
weiter.<br>
<strong>8.</strong> Der Nutzer drückt erneut den Taster.<br>
<strong>9.</strong> Das Fahrzeug befindet sich im Ruhemodus.<br>
<strong>10.</strong> Der Nutzer schatet das System durch den Zentralschalter aus.<br>
</p><br>
<p>
Anhand dieser Anwendungsbeispiele konnten wir Requirements definieren, welche unter folgenden Link zu finden sind:<br>
<h3>[Projekt-Requirements](https://gitlab.rz.htw-berlin.de/c71_cse/2021ws_team2/-/requirements_management/requirements)</h3>
</p><br>