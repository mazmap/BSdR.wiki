# Dokumentation

## Blöcke

| Block                 | Paremeter                                                    | Erklärung                                                    |
| --------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| `lineNotice`          | `speed`: Geschwindigkeit [0-100]<br />`direction`: Richtung [-1: rückwärts oder 1: vorwärts]<br />`kp`: Konstante für Proportional [default: 3.5]<br />`ki`: Konstante für Proportional [default: 0]<br />`kd`: Konstante für Differential [default: 0]<br /> | Folgt über den mittleren Farbsensor einer Linie, bis der äußere Farbsensor eine schwarze Linie erkennt |
| `gyroStraightToLine`  | `kp`: Konstante für Proportional [default: 1.6 oder -2]<br />`target`: Zielwert für den Gyrosensor [default: 0]<br />`v`: Geschwindigkeit [0-100]<br />`dir`: Richtung [-1 oder 1] | Mithilfe des Gyrosensors gerade nach vorne/hinten fahren, bis der mittlere (!) Farbsensor (auf Port 4) eine Linie erkennt |
| `gyroStraightTimeV`   | `kp`: Proportionalitätskonstante<br />`time`: Zeit, die gefahren werden soll<br /><br />`v`: Geschwindigkeit<br />`target`: "Gradlinie", auf welcher gefahren wird, default = 0<br />`dir`: Richtung [1; -1] | Geradeausfahren mit einer bestimmten Geschwindikeit für eine bestimmte Zeit basierend auf Proportional-Regler. Integral und Differenzial fehlen, da nicht verwendet. |
| `pidGyroStraight`     | `kp`: Proportionalskonstante <br />`kd`: Differenzialkonstante<br />`target`: Zielwert | Fährt solange nach vorne, bis Lichtsensor an Port 4 einen Wert kleiner als 8 misst.<br />Funktioniert auf Basis eines PID-Reglers, daher auch der Name.<br />Allerdings sind in Verwendung `kd` und `ki` oft einfach gleich null gesetzt, da das Finden eines passenden Wertes oft astronomisch schwer ist. |
| `pidGyroStraightTime` | `kp`: Proportionalitätskonstante<br /> `target`: "Gradlinie", auf welcher gefahren wird, default = 0<br />`t`: Zeit, die gefahren werden soll<br />`dir`: Richtung [1; -1] | Name ist irreführend. Einfacher Proportional-Regler zum Geradeausfahren für eine bestimmte Zeit lang. Integral und Differenzial zwar integriert, jedoch per default = 0 und Parameter entfernt.<br />Damit ist Umbenennung in `gyroStraightTime` sinnvoll, sofern keine Komplikationen auftreten. |
| `alignToAngle`        | `a`: Winkel [0 - 360]<br />`v`: Geschwindigkeit [0 - 100]    | Ausrichtungsprogramm: Richtet sich nach dem übergebenen Winkel `a` aus |
| `alignToZeronew`      | -                                                            | Ausrichtungsprogramm: Zuvor muss ein Nullwinkel (`angleZero`) festgelegt worden sein, zu dem dann auf die optimalste Weise zurück gekehrt wird. |
| `fahre bis linie`     | -                                                            | Fährt solange nach vorne bis der Lichtsensor auf Port 4 eine schwarze Linie erkennt (Lichtreflexion < 10) - ACHTUNG: Gesteuert - Ist zu löschen! |
| `turnGyro`            | `degrees`: Zu drehende Grad, ausgehend vom Nullpunkt<br />`v`: Drehgeschwindigkeit | Unoptimiertes Teilprogramm zum drehen um eine bestimmte Gradanzahl. ACHTUNG: Immer relativ vom Nullpunkt! |
| `proportional`        | `speed`: Geschwindigkeit [0 - 100]<br />`direction`: Richtung [1; -1]<br />`duration`: Zeitspanne |                                                              |

