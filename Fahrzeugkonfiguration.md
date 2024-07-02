<!--Fahrzeugkonfiguration -->

- [Konfiguration des Fahrtenreglers](#konfiguration-des-fahrtenreglers)
	- [Feststellen auf welche Art von Motor der Fahrtenregler konfiguriert ist](#feststellen-auf-welche-art-von-motor-der-fahrtenregler-konfiguriert-ist)
	- [Steuersignale bekannt geben](#steuersignale-bekannt-geben)
		- [Das Steuersignal](#das-steuersignal)
		- [Grundprogramm für die Konfiguration vorbereiten](#grundprogramm-für-die-konfiguration-vorbereiten)
		- [Steuersignale im Fahrtenregler einspeichern](#steuersignale-im-fahrtenregler-einspeichern)
		- [Einstellungen testen](#einstellungen-testen)
		- [Grundprogramm für die Konfiguration nachbereiten](#grundprogramm-für-die-konfiguration-nachbereiten)
	- [Fehlerbehebung](#fehlerbehebung)
- [Konfiguration des Servos für die Fahrzeuglenkung](#konfiguration-des-servos-für-die-fahrzeuglenkung)
	- [Vorbereitung am Grundprogramm](#vorbereitung-am-grundprogramm)
	- [Extremwerte des Servos bestimmen](#extremwerte-des-servos-bestimmen)
	- [Ermittelte Werte überprüfen](#ermittelte-werte-überprüfen)


# Konfiguration des Fahrtenreglers

Der Fahrtenregler des Fahrzeuges muss vor der ersten Verwendung konfiguriert werden. Der Fahrtenregler setzt das Steuersignal des Mikrocontrollers in einen Motorstrom um. Diese Übersetzung des Steuersignals ermöglicht die Steuerung der Fahrgeschwindigkeit und Fahrrichtung. Damit der Fahrtenregler seiner Aufgabe nachkommen kann, muss einmalig die Information über das Steuersignal dem Fahrtenregler bekannt gegeben werden.

Folgende Informationen benötigt der Fahrtenregler, damit dieser fehlerfrei den Motor ansteuern kann:
* Informationen über die Art des Motors (bürstenloser Motor oder Bürstenmotor)
* Steuersignal für den Stillstand des Motors
* Steuersignal für vollgas voraus
* Steuersignal für volle Bremse bzw. vollgas rückwärts

Zur Zeit nutzen wir den TBLE-04S von TAMIYA. Die [TBLE-04S Bedienungsanleitung](https://cdn.simba-dickie-group.de/downloads/300045069/300045069_TBLE-04S.pdf) haben wir hier verlinkt. Sollten Sie einen anderen Fahrtenregler nutzen, dann nehmen Sie für die Konfiguration die entsprechende Bedienungsanleitung zur Hand. Die folgende Beschreibung gilt bis auf die fahrtenreglerspezifischen Einstellungen auch für andere Fahrtenregler.

## Feststellen auf welche Art von Motor der Fahrtenregler konfiguriert ist
Im Fahrzeugset von TAMIYA ist ein Bürstenmotor enthalten. Wenn Sie sich einen bürstenlosen Motor beschafft haben oder ein anderes Fahrzeugmodell mit einem bürstenlosen Motor beschafft haben, dann müssen Sie den Fahrtenregler entsprechend umkonfigurieren. Es sollte niemals ein bürstenloser Motor mit einem Fahrtenregler verwendet werden, der auf Bürstenmotor eingestellt ist und andersrum. Andernfalls können Motor und Fahrtenregler Schaden nehmen.

Beim Einschalten des Fahrtenreglers sollte dieser zweimal grün 🟢🟢 aufleuchten, in diesem Fall ist der Fahrtenregler auf Bürstenmotor eingestellt. Dies ist der Auslieferungszustand des Fahrtenreglers. Sollte er zweimal orange aufleuchten, dann müssen Sie den Fahrtenregler entsprechend der Bedienungsanleitung umkonfigurieren. 

## Steuersignale bekannt geben
Damit über den Mikrocontroller der Fahrtenregler angesprochen werden kann, muss zwischen Fahrtenregler und Mikrocontroller ein Steuersignal verwendet werden, welches beiden Teilnehmern bekannt ist. 

### Das Steuersignal
Als Steuersignal wird ein sogenanntes pulsweitenmoduliertes oder kurz PWM-Signal verwendet. Das Signal sieht wie folgt aus:
```mermaid
xychart-beta
    title "PWM-Signal"
     x-axis "Zeit" [0 ms, 0 ms, 2 ms, 2 ms, 4 ms, 6 ms, 8 ms,  10 m,  12 ms, 14 ms, 16 ms, 18 ms, 20 ms, 20 ms, 22 ms, 22 ms , 24 ms]
    y-axis "Spannung" 0 --> 5
    line [0,5, 5, 0, 0, 0, 0, 0, 0, 0, 0 ,0 ,0, 5, 5, 0 , 0]
```
Das Signal hat zwei Zustände, einen _high_-Zustand und einen _low_-Zustand. Wenn Sie das Signal auf dem Board vermessen würden, dann würden Sie für den _high_-Zustand 5 Volt messen und für den _low_-Zustand 0 Volt messen. Das Signal ist für unseren Anwendungsfall immer 20 ms lang und wiederholt sich nach den 20 ms. Je nachdem, ob Sie schnell fahren wollen, rückwärts fahren oder stehen bleiben wollen, variiert die Länge des _high_-Zustandes. 

### Grundprogramm für die Konfiguration vorbereiten
Damit die Konfiguration des Fahrtenreglers vorgenommen werden kann, muss das Grundprogramm des Fahrzeuges leicht modifiziert werden. Wir haben die maximale Geschwindigkeit, die einprogrammiert werden kann, auf 30 % gedrosselt. Unserer Erfahrung nach reicht diese Geschwindigkeit für die ersten Programmierversuche völlig aus. Später, wenn das Fahrzeug gut durch den Parcours kommt, kann die Maximalgeschwindigkeit noch erhöht werden. Für die Konfiguration des Fahrtenreglers müssen wir aber die Drosselung der Maximalgeschwindigkeit entfernen. Hierzu ändern Sie aus der `CrazyCarMain.c`-Datei die folgende Zeile
```c
int main (void)
{
	initMikroController(); //Initialisierung des Mikrocontrollers
	//while(1) { testServo(); }//<== Initialisierung  Servo

	initServo(928, 744, 604);  //<== Volllinks, Gerade, Vollrechts eintragen, Servo, 
	initFahr(30); // klein anfangen, bis Fahrzeug sicher faehrt

	servo(0); //Ansteuerung des Servos (GERADEAUS)
	fahr(0);  //Ansteuerung des Fahrtenreglers (STOP)
```
zu
```c
	initFahr(100); // klein anfangen, bis 
```
Anschließend
* kompilieren Sie das Programm mit `make all`,
* stellen Sie den Programmieradapter auf Programmiermodus,
* programmieren Sie das Fahrzeug mit `program`,
* stellen Sie den Programmieradapter auf Datenmodus,
* öffnen Sie das Terminal,
* verbinden Sie sich mit den Mikrocontroller und
* lassen Sie mit `log++ ` die aktuellen Sensor- und Aktoren-Werte ausgeben. 
### Steuersignale im Fahrtenregler einspeichern
Damit das Einspeichern der Steuersignale in den Fahrtenregler fehlerfrei funktioniert, müssen Sie sich streng an die folgende Prozedur halten:
1. Fahrtenregler einschalten
2. Über das Terminal mit `f0 ` stehenbleiben kommandieren.
   - Überprüfen Sie im Terminal, ob der Befehl übernommen wurde. Im Log wird Ihnen der aktuelle Wert angezeigt.
3. Den _Set_-Knopf am Fahrtenregler lange drücken und gedrückt halten.
   - Die LED des Fahrtenreglers leuchtet in der Reihenfolge rot, grün, orange 🔴🟢🟡 zyklisch auf.
   - Den _Set_-Knopf in dem Moment loslassen, in dem die LED rot 🔴 aufleuchtet.
   - Die LED beginnt rot zu blinken.
4. Über das Terminal mit `f100 ` volle Fahrt voraus kommandieren.
   - Überprüfen Sie im Terminal, ob der Befehl übernommen wurde. Im Log wird Ihnen der aktuelle Wert angezeigt.
5. Den _Set_-Knopf einmal drücken.
   - Die LED blinkt zweimal auf.
6. Über das Terminal mit `f-100 ` volle Fahrt zurück kommandieren.
   - Überprüfen Sie im Terminal, ob der Befehl übernommen wurde.
7. Den _Set_-Knopf einmal drücken.
   - Die LED geht aus.
8. Über das Terminal mit `f0 ` stehen bleiben kommandieren.
   - Überprüfen Sie im Terminal, ob der Befehl übernommen wurde.
9. Fahrtenregler ausschalten

### Einstellungen testen
Schalten Sie den Fahrtenregler wieder ein und testen Sie verschiedene Vorgaben über das Terminal:
* `f20 `
* `f-20 `
* `f0 `
* `f100 `
* `f0 `

### Grundprogramm für die Konfiguration nachbereiten
Abschließend müssen Sie die Änderung im Grundprogramm wieder zurücknehmen. Ändern Sie die entsprechende Stelle zu:
```c
	initFahr(30); // klein anfangen, bis 
```
Anschließend
* kompilieren Sie das Programm mit `make all`,
* stellen Sie den Programmieradapter auf Programmiermodus und
* programmieren Sie das Fahrzeug mit `program`

## Fehlerbehebung

Mit dem Fahrtenregler TBLE-04S von TAMIYA haben wir festgestellt, dass dieser es nicht verträgt, wenn beim Einschalten des Fahrtenreglers bereits das Steuersignal eine Geschwindigkeit ungleich null vorgibt. Daher sollten Sie Ihr Fahrzeug immer mit der folgenden Prozedur starten
* Schalterstellung des Mäuseklavier auf 0 0 0 0 einstellen.
* Die Platine einschalten.
* Den Fahrtenregler einschalten.
* Am Mäuseklavier ihr Programm auswählen.
* Reset-Button auf der Platine drücken, um ihr Programm zu starten. 

Des Weiteren haben wir festgestellt, dass der Fahrtenregler nach längerer Zeit ohne Spannungsversorgung seine Konfiguration verliert. In diesem Fall müssen Sie den Fahrtenregler nach der oben beschriebenen Prozedur neu konfigurieren.

# Konfiguration des Servos für die Fahrzeuglenkung
In diesem Kapitel wird beschrieben, wie Sie den Servo für die Steuerung des Fahrzeuges konfigurieren. Die Konfiguration müssen Sie sehr gewissenhaft ausführen, da ansonsten im laufenden Betrieb der Servo beschädigt werden kann. Dies hat zur Folge, dass Sie den defekten Servo aus Ihrem Fahrzeug ausbauen und einen neuen Servo beschaffen und in Ihr Fahrzeug einbauen müssen.

## Vorbereitung am Grundprogramm
Damit die Konfiguration des Servos vorgenommen werden kann, muss das Grundprogramm des Fahrzeuges leicht modifiziert werden. Hierzu entfernen Sie die Kommentarzeichen `//` aus der `CrazyCarMain.c`-Datei 
```c
int main (void)
{
	initMikroController(); //Initialisierung des Mikrocontrollers
	//while(1) { testServo(); }//<== Initialisierung  Servo

	initServo(928, 744, 604);  //<== Volllinks, Gerade, Vollrechts eintragen, Servo, 
```
an der Stelle, an der die `testServo()`-Funktion aufgerufen wird. Ihr Quellcode sollte anschließend wie folgt aussehen:
```c
int main (void)
{
	initMikroController(); //Initialisierung des Mikrocontrollers
	while(1) { testServo(); }//<== Initialisierung  Servo

	initServo(928, 744, 604);  //<== Volllinks, Gerade, Vollrechts eintragen, Servo, 
```
Anschließend
* kompilieren Sie das Programm mit `make all`,
* stellen Sie den Programmieradapter auf Programmiermodus,
* programmieren Sie das Fahrzeug mit `program` und
* stellen Sie den Programmieradapter auf Datenmodus.

## Extremwerte des Servos bestimmen

In diesem Schritt sollen die Extremwerte (voller Lenkeinschlag links, voller Lenkeinschlag rechts) des Servos bestimmt werden. Des Weiteren soll ein ungefährer Wert für die Geradeausfahrt bestimmt werden.

* Öffnen Sie das Terminal.
* Schalten Sie den Fahrtenregler ein.
* Reseten Sie die Platine.

🔥 Bei der folgenden Prozedur kann der Servo zerstört werden, wenn Sie den Servo über den Anschlag des Lenkgestänges hinaus ansteuern. Wenn Ihr Servo an den Anschlag des Lenkgestänges gelangt, fängt der Servo leise und dauerhaft an zu brummen. In diesem Fall müssen Sie die Auslenkung des Servos zwei Schritte zurück in die entgegengesetzte Richtung kommandieren.

1. Mit den Tasten + und - können Sie den Servo Schritt für Schritt nach rechts bzw. links ansteuern. Im Terminal wird Ihnen der aktuelle Ansteuerungswert für den Servo angezeigt.
2. Fahren Sie mit dem Auslenken des Servos fort, bis Sie ein leises dauerhaftes Brummen am Servo vernehmen. Sofort die Auslenkung des Servos zwei Schritte zurück in die entgegengesetzte Richtung kommandieren.
3. Notieren Sie sich den Wert, der Ihnen im Terminal angezeigt wird.

Wiederholen Sie die Prozedur für den zweiten Extremwert.

* Abschließend versuchen Sie die Lenkung des Fahrzeuges ungefähr mittig auszurichten. Notieren Sie sich auch diesen Wert.

Sie sollten jetzt drei Werte notiert haben:
* voll links einschlagen
* voll rechts einschlagen
* geradeaus lenken

Die gefunden Werte tragen Sie in die `initServo(Linkswert, Geradeauswert, Rechtswert)`- Funktion ein. Außerdem fügen Sie die Kommentarzeichen wieder an die Stelle `testServo()` ein.

Ihr Quellcode sollte in etwa so aussehen:
```c
int main (void)
{
	initMikroController(); //Initialisierung des Mikrocontrollers
	//while(1) { testServo(); }//<== Initialisierung  Servo

	initServo(928, 744, 604);  //<== Volllinks, Gerade, Vollrechts eintragen, Servo, 
```
Natürlich haben Sie für die `initServo()`-Funktion Ihre eigenen Werte eingetragen. Übrigens müssen Sie diese Prozedur immer dann wiederholen, wenn Sie Ihren Servo einmal neu eingebaut haben oder Ihr Programm auf ein anderes Fahrzeug bringen. Die Werte die Sie ermittelt haben, kompensieren sozusagen die mechanische Ungenauigkeit beim Einbau des Servos.

Anschließend
* kompilieren Sie das Programm mit `make all`,
* stellen Sie den Programmieradapter auf Programmiermodus,
* programmieren Sie das Fahrzeug mit `program`,
* stellen Sie den Programmieradapter auf Datenmodus,
* öffnen Sie das Terminal und
* verbinden Sie sich mit dem Mikrocontroller mit dem `connect`-Button.

## Ermittelte Werte überprüfen
Abschließend überprüfen Sie die vorgenommenen Konfigurationen.
Hierzu kommandieren Sie über das Terminal mit 
* `s10 ` voll rechts
* `s0 ` geradeaus
* `s-10 ` voll links
* `s5 ` halb rechts
* `s-5 ` halb links
* `s1 ` ein bisschen rechts

🔥 Der Servo darf in keinem Fall durch Brummen eine Überlastung signalisieren, wenn ja, dann muss der entsprechende Extremwert erneut bestimmt und korrigiert werden!