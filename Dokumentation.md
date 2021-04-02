# Dokumentation

## Blöcke

| Block                | Paremeter                                                    | Erklärung                                                    |
| -------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| `lineNotice`         | `speed`: Geschwindigkeit [0-100]<br />`direction`: Richtung [-1: rückwärts oder 1: vorwärts]<br />`kp`: Konstante für Proportional [default: 3.5]<br />`ki`: Konstante für Proportional [default: 0]<br />`kd`: Konstante für Differential [default: 0]<br /> | Folgt über den mittleren Farbsensor einer Linie, bis der äußere Farbsensor eine schwarze Linie erkennt |
| `gyroStraightToLine` | `kd`: Konstante für Proportional [default: 1.6 oder -2]<br />`target`: Zielwert für den Gyrosensor [default: 0]<br />`v`: Geschwindigkeit [0-100]<br />`dir`: Richtung [-1 oder 1] | Mithilfe des Gyrosensors gerade nach vorne/hinten fahren, bis der mittlere (!) Farbsensor eine Linie erkennt |
| `gyroStraightTimeV`  |                                                              |                                                              |
| `alignToAngle`       | `a`: Winkel [0 - 360]<br />`v`: Geschwindigkeit [0 - 100]    | Ausrichtungsprogramm: Richtet sich nach dem übergebenen Winkel `a` aus |
| `alignToZeronew`     | -                                                            | Ausrichtungsprogramm: Zuvor muss ein Nullwinkel (`angleZero`) festgelegt worden sein, zu dem dann auf die optimalste Weise zurück gekehrt wird. |
|                      |                                                              |                                                              |
|                      |                                                              |                                                              |

