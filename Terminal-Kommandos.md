<!-- Terminal Kommandos -->

- [Häufig genutzte Kommandos](#häufig-genutzte-kommandos)
  - [s\[-10 .. 10\]\_](#s-10--10_)
  - [f\[-100 .. 100\]\_](#f-100--100_)
  - [log\_](#log_)
  - [cm\_](#cm_)
  - [log+\_](#log_-1)
  - [log++\_](#log_-2)
- [Weitere selten genutzte Befehle](#weitere-selten-genutzte-befehle)
  - [hs\_ / hs\[1 ..6\]\_](#hs_--hs1-6_)
  - [ha\_ / ha+\_](#ha_--ha_)
  - [my\[a,b,c\]\[−32.768 .. 32.767\]\_](#myabc32768--32767_)
  - [log\[l,v,r\]\_](#loglvr_)
  - [mm\[0 .. 9\]\_](#mm0--9_)


Mit dem Terminal können im laufenden Betrieb Daten mit dem Fahrzeug ausgetauscht werden. Es können einerseits Betriebsdaten, wie Sensorwerte oder aktuelle Einstellungen, vom Fahrzeug zum PC übertragen werden, andererseits kann das Fahrzeug auch direkt über den PC kommandiert werden, sozusagen ferngesteuert werden. 

# Häufig genutzte Kommandos 
> [!IMPORTANT]
> Jedem Kommando muss ein 🔥 Leerzeichen 🔥 angefügt werden, damit es ausgeführt wird. Dies wird mit einem _ (Unterstrich) im Namen angezeigt.

## s[-10 .. 10]_
Mit `s-10 ` bis `s10 ` wird der Lenkeinschlag angesteuert. 
  * nur ganzzahlige Werte sind erlaubt (... ,-1 ,0 ,1 ,2 ,...)
  * `s-10 ` entspricht voll links
  * `s10 ` entspricht voll rechts 
  * `s0 ` entspricht geradeaus

## f[-100 .. 100]_
Mit `f-100 ` bis `f100 ` wird die Fahrgeschwindigkeit angesteuert. 
  * nur ganzzahlige Werte sind erlaubt (... ,-1 ,0 ,1 ,2 ,...)
  * `f-100 ` entspricht voll rückwärts
  * `f100 ` entspricht voll vorwärts
  * `f0 ` entspricht stopp
  * Der Minimalwert entspricht `f18 ` bzw. `-f18 `. Alle Werte unterhalb dieser Schwelle werden zu Null gesetzt. Im aktuellen Release des Grundprogramms wurde dieser Minimalwert auf 12 heruntergesetzt.
  * Im Grundprogramm ist eine Geschwindigkeitsdrossel eingebaut, die im Urzustand auf `f30 ` gesetzt ist. Alle Kommandos oberhalb dieses Drosselwertes werden ignoriert.

## log_
Mit `log ` werden die Rohdaten der drei Sensoren ausgegeben. 
* Jede Datenzeile wird durch ein Zeitstempel angeführt.
* Wenn die Batteriespannung unter einem bestimmten Wert fällt, dann wird zusätzlich der Messwert der Batterie angegeben.
* Beim Ausschalten der Datenausgabe wird immer der aktuelle Messwert der Batterie ausgegeben.

## cm_ 
Mit `cm ` wird im log-Modus zwischen der Ausgabe in cm und den Rohdaten (Messwerten) gewechselt.
* Diese Funktion funktioniert erst, wenn Sie die Linearisierung der Sensordaten implementiert haben. 

## log+_ 
 Mit `log+ ` werden zusätzlich zu den Sensordaten noch der Servo- und Fahrtenregler-Wert ausgegeben.

## log++_
Mit `log++ ` werden zusätzlich zu den Sensor-, Servo- und Fahrtenregler-Wert noch die Inhalte der Hilfsvariablen _h1, h2, h3_ und _hs_ ausgegeben.
 * Die Hilfsvariablen können genutzt werden, um Ergebnisse von eigenen Berechnungen auszugeben. Hierzu müssen Sie die auszugebenden Daten im Programm auf `ausgabe1`, `ausgabe2` bzw. `ausgabe3` schreiben.
 * Mit `ausgabeT` können Sie eine Textausgabe in die Ausgabe _hs_ schreiben. Maximale Länge von 16 Zeichen.

# Weitere selten genutzte Befehle

## hs_ / hs[1 ..6]_
Aufzeichnung von Live-Daten. Es können bis zu 6 Sekunden Daten ins EEPROM geschrieben werden, pro 100 Millisekunden (ms) ein Datensatz. Der nicht flüchtige Speicher sorgt dafür, dass die Daten nach dem Ausschalten oder einem Reset noch verfügbar sind.

## ha_ / ha+_
Ausgabe der gespeicherten Daten

## my[a,b,c][−32.768 .. 32.767]_
Die Zahl wird der jeweiligen Programmvariablen myInt1, myInt2, myInt3 zugewiesen.

## log[l,v,r]_
Nur Ausgabe der angeforderten Sensorwerte, links, vorne, rechts

## mm[0 .. 9]_
Wahl des Betriebsmodus
| via Terminal | via Mäuseklavier | Betriebsmodus |
| --- | --- | --- |
| mm0 | s2 = aus, s1 = aus | Terminalbetrieb |
| mm1 | s2 = aus, s1 = an  | `fahren1()`|
| mm2 | s2 = an, s1 = aus  | `fahren2()`|
| mm3 | s2 = an, s1 = an  | frei |
| mm4-8 |  | frei |
| mm9 |  | Fahrzeug stoppt |

Schalter s3 aktiviert die Datenspeicherung nach einem Reset, 6 Sekunden werden Daten ins EEPROM geschrieben (ein Datensatz pro 100ms).

