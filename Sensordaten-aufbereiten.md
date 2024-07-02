<!-- Sensordaten aufbereiten -->

- [Funktion des Abstandssensors](#funktion-des-abstandssensors)
- [Welche Messdaten liefert der Abstandssensor](#welche-messdaten-liefert-der-abstandssensor)
- [Digitalisierung der Messdaten](#digitalisierung-der-messdaten)
  - [Exkurs Genauigkeit bzw. Auflösung des ADC](#exkurs-genauigkeit-bzw-auflösung-des-adc)
- [Linearisierung der Messdaten](#linearisierung-der-messdaten)
  - [Vermessung der Sensoren](#vermessung-der-sensoren)
  - [Darstellung der Sensorkennlinie](#darstellung-der-sensorkennlinie)
  - [Bestimmung der Konstanten A und B](#bestimmung-der-konstanten-a-und-b)
  - [Umstellen der gefundenen Formel](#umstellen-der-gefundenen-formel)
  - [Konstanten A und B im Programm bekannt geben](#konstanten-a-und-b-im-programm-bekannt-geben)
  - [Linearisierung implementieren](#linearisierung-implementieren)
  - [Grenzen der Formel](#grenzen-der-formel)
  - [Winkelfunktion](#winkelfunktion)
  - [Implementierung überprüfen](#implementierung-überprüfen)
- [Andere Sensoren](#andere-sensoren)


Wir haben für unser Projekt unterschiedlichste Abstandssensoren ausgetestet und seit einiger Zeit verwenden wir vorzugsweise den [_GP2Y0A02YK_](https://cdn-shop.adafruit.com/product-files/1031/GP2Y0A02YK-DATA-SHEET.PDF) von _SHARP_, einen Infarotsensor mit einem Positions Sensitiven Detektor nach dem Messprinzip von Tokuji Okada.

Der Sensor bietet für das Projekt die folgenden Vorteile:
* hohe Messrate
* geringe Kosten
* ausreichend Genauigkeit
* hohe Zuverlässigkeit

# Funktion des Abstandssensors
Der prinzipielle Aufbau des Abstandssensors ist in der folgenden Abbildung dargestellt:

![okada1](images/okada1.svg)

1. Der Sensor sendet ein Infrarotsignal aus. 
2. Dieses Signal wird von einem Hindernis wie beispielsweise eine Wand reflektiert. 
3. Das reflektierte Signal trifft wieder auf den Sensor. 
4. Durch einen kleinen Schlitz am Sensor gelangt das reflektierte Infrarotsignal auf das sensitive Element des Sensors. 
5. Je nach Abstand fällt das Infrarotsignal mit einem unterschiedlichen Winkel durch den Schlitz und damit trifft das Signal an eine jeweils andere Stelle des sensitiven Elements.

![okada2](images/okada2.svg)

6. Das sensitive Element ist ein Positions Sensitiver Detektor, der je nach Position des empfangenen Signals eine unterschiedliche Spannung am Ausgang des Sensors ausgibt.

# Welche Messdaten liefert der Abstandssensor
Wie bereits erwähnt, wird am Ausgang des Sensors eine Spannung ausgegeben, die abhängig von der Distanz des reflektierten Signals ist.

Die Messapertur hat zur Folge, dass das Ausgangssignal nicht linear und proportional zum gemessenen Abstand ist. Das Ausgangssignal ist antiproportional zum Abstand, wie in der folgenden Abbildung dargestellt:
```mermaid
xychart-beta
    title "Spannung am Ausgang des Abstandssensors"
     x-axis "Abstand (cm)" [5,10,15,20,25,30,35,40,45,50,55,60,65,70,75,80,85,90,95,100,105,110,115,120,125,130,135,140,145,150,155,160,165,170]
    y-axis "Spannung (V)" 0 --> 2.6
    line [1.17,2.08,2.5,2.48,2.24,1.97,1.68,1.45,1.28,1.14,1.02,0.93,0.85,0.78,0.72,0.67,0.62,0.58,0.54,0.51,0.48,0.45,0.43,0.41,0.39,0.37,0.35,0.33,0.32,0.3,0.29,0.28,0.26,0.25]
```

Wir können anhand der Abbildung des Weiteren erkennen, dass einige Messwerte des Abstandsensors für zwei verschiedene Abstände ausgegeben werden. Der Sensor ist in einem gewissen Bereich nicht eindeutig (surjektive Funktion). Diese Problematik werden wir zu einem späteren Zeitpunkt noch einmal aufgreifen und geeignete Maßnahmen für eine eindeutige Messwertzuweisung implementieren.

Zuerst stellt sich die Frage, wie die Messwerte, in diesem konkreten Fall eine Spannung, in den Mikrocontroller gelangen. Hierzu müssen wir die Messwerte digitalisieren.

# Digitalisierung der Messdaten
Digitalisierung, was ist das eigentlich? Zur Zeit ist das ja in aller Munde. Jedoch ist damit was anderes gemeint, als das, was die Techniker und Technikerinnen unter dem Begriff Digitalisierung verstehen. 
* Im Geschäftswesen versteht man unter der Digitalisierung die Verarbeitung von Daten auf einem elektronischen Gerät ohne Papierausdrucke und ohne oder mit wenig menschlicher Nachbearbeitung. Der richtige Fachbegriff hierfür lautet _digitale Transformation_.
* Digitalisierung im ursprünglichen Sinne, wie sie Mitte der 50er bis etwa Mitte der 2010 eindeutig verwendet wurde, ist die Wandlung von analogen Werten zu digitalen Werten.

Analoge Werte sind Werte, die stufenlos sind. Sie können beliebig genau dargestellt werden. In unserem Beispiel heißt das, dass wir für jeden Abstand einen beliebig genauen Spannungswert erhalten. Nehmen wir den Spannungswert, den der Sensor bei 40 cm Abstand am Ausgang des Sensors ausgibt. Der Spannungswert beträgt beispielsweise 1,451979472 V. Das ist viel genauer als ein übliches Messgerät messen kann, genauer als der Sensor Abstände aufnehmen kann und auch genauer als unser Mikrocontroller die Messwerte aufnehmen kann. 

Da stellt sich natürlich zuerst die Frage, wie genau unser Mikrocontroller die Messwerte aufnehmen kann. Im Mikrocontroller ist ein sogenannter Analog zu Digital Converter kurz ADC verbaut. Dieser hat eine Auflösung von 10 bit, das entspricht $2^{10} = 1024$ Werte. Wenn man der Null einen eigenen Wert zuspricht, dann kann der ADC Werte von 0 bis 1023 ausgeben. Geben wir dem ADC eine Referenz von 2,5 V, dem maximalen Ausgangswert des Sensors, dann gibt der ADC für 0 V eine 0 aus und für 2,5 V eine 1023. Soll ein beliebiger analoger Messwert $U_{\mathrm{analog}}$ vom ADC in einen digitalen Messwert $U_{\mathrm{digital}}$ gewandelt werden, dann gilt:
$$U_{\mathrm{digital}} = U_{\mathrm{analog}} \cdot \frac{1023}{2,5 \mathrm{V}}$$

Aus den Spannungen am Ausgang des Abstandssensors werden die Digitalwerte am Ausgang des ADCs wie folgend dargestellt:
```mermaid
xychart-beta
    title "Digitalwert im Mikrocontroller"
     x-axis "Abstand (cm)" [5,10,15,20,25,30,35,40,45,50,55,60,65,70,75,80,85,90,95,100,105,110,115,120,125,130,135,140,145,150,155,160,165,170]
    y-axis "Digitalwert" 0 --> 1023
    line [477,850,1023,1015,916,808,685,594,522,465,419,380,347,319,294,273,254,237,222,209,197,185,175,166,157,150,142,135,129,123,118,112,108,103]
```
Stellen wir die Wandlung von analogen Messwerten in digitale Messwerte nochmal bildlich dar:

![digitalisierung](images/digitalisierung.svg)

## Exkurs Genauigkeit bzw. Auflösung des ADC
Stellen wir die Formel zur Wandlung der Analogwerte in Digitalwerte so um, dass wir die Analogwerte berechnen können, dann ergibt sich der folgende Zusammenhang:
$$U_{\mathrm{analog}} = U_{\mathrm{digital}} \cdot \frac{2,5 \mathrm{V}}{1023}$$
Tragen wir jetzt für den digitalen Messwert eine 1 ein:
$$U_{\mathrm{analog}} = 1 \cdot \frac{2,5 \mathrm{V}}{1023} \approx 0,0025 \mathrm{V} $$
Die Genauigkeit mit der, der ADC die Analogwerte wandeln kann, beträgt etwa $0,0025 \mathrm{V}$. Streng genommen ist dies nicht die Genauigkeit des ADCs, sondern die Auflösung des ADCs. In die Genauigkeit des ADCs spielen viele weitere Faktoren rein, wie Nichtlinearitäten und Nullpunktversatz. Die tatsächliche Genauigkeit ist immer schlechter als die Auflösung des ADCs. 

# Linearisierung der Messdaten
Damit wir die Messdaten linearisieren können, müssen wir zuerst die Sensordaten vermessen.

## Vermessung der Sensoren
Verbinden Sie die Platine des Fahrzeuges mit dem Programmierkabel und das Programmierkabel mit dem PC. Stellen Sie den Programmieradapter auf Datenmodus um und starten Sie das Terminal. Stellen Sie im Terminal eine Verbindung zur Platine her, reseten Sie die Platine und führen Sie das Kommando `log ` aus. Das Terminal gibt Ihnen im Sekundentakt die digitalen Messwerte der Abstandssensoren aus. 

Machen Sie einen Screen-Shot der folgenden Tabelle und notieren Sie sich die Messwerte des Sensors.

| Abstand vom Sensor gemessen | Links | Mitte | Rechts | Mittelwert |
| --- | --- | --- | --- | --- |
| 5 cm |  |  |  |  |
| 10 cm |  |  |  |  |
| 15 cm |  |  |  |  |
| 20 cm |  |  |  |  |
| 25 cm |  |  |  |  |
| 30 cm 📌 |  |  |  |  |
| 50 cm |  |  |  |  |
| 70 cm |  |  |  |  |
| 90 cm |  |  |  |  |
| 110 cm |  |  |  |  |
| 130 cm 📌|  |  |  |  |
| 150 cm |  |  |  |  |
| 170 cm |  |  |  |  |

## Darstellung der Sensorkennlinie
Zeichnen Sie die Funktionen des digitalen Messwert $U_{\mathrm{digital}}$ in Abhängigkeit des Abstandes $d$ zu $U_{\mathrm{digital}} = f(d)$ und markieren Sie die beiden mit dem 📌 gekennzeichneten Messwerte in den von Ihnen erstellten Funktionsgraphen.

## Bestimmung der Konstanten A und B
Stellen Sie für die beiden Funktionsstützpunkte zwei Gleichungen für eine Hyperbelfunktion auf. Zur Erinnerung eine Hyperbelfunktion hat die folgende Form:
$$f(x) = A \cdot x^{-1}+B$$
Für unseren Fall ist die Funktion 
$$f(x) = U_{\mathrm{digital}} (d)$$
Lösen Sie das Gleichungssystem und bestimmen Sie damit die Konstanten A und B.

## Umstellen der gefundenen Formel
Im vorangegangenen Kapitel haben wir die beiden Konstanten A und B bestimmt und sind mit der Formel
$$U_{\mathrm{digital}} = \frac{A}{d} + B$$
in der Lage für jeden Abstand den entsprechenden digitalen Messwert zu berechnen. Für unseren Fall muss jedoch aus einem digitalen Messwert ein Abstand berechnet werden. Daher muss die Formel noch nach $d$ umgestellt werden. Stellen Sie die Formel entsprechend um.

## Konstanten A und B im Programm bekannt geben
Man könnte für die Linearisierung die beiden Werte für die Konstanten A und B direkt im Programmcode verwenden. Dies gilt jedoch als schlechter Programmierstil, da dadurch der Code sehr schwer lesbar wird. Mann spricht diesbezüglich von sogenannten _magic numbers_ oder auch _hard coded values_. Sprich Zahlen, die irgendwo im Quellcode auftauchen und für Dritte nicht nachvollziehbar sind, woher die Zahlen kommen und was die Bedeutung dieser Zahlen ist.

Dagegen gilt es als guter Stil die Konstanten als solche in einer Header-Datei zu definieren. Hierzu verwenden wir das `global.h` File:
```c
// Faktoren A und B für Hyperbelgleichung
#define A 21014 // Eingetragene Zahlen sind nur Beispiele 
#define B -13 // Eingetragene Zahlen sind nur Beispiele 
```
Jetzt könne die Werte für A und B über die Konstanten A und B abgerufen werden und die Bedeutung ist für den Leser des Quellcodes klar. 

## Linearisierung implementieren
Nun können Sie mit der Implementierung der Linearisierung beginnen. Hierzu nutzen Sie die bereits vorbereitete Funktion
```c
uint16_t  linearisierungAD(uint16_t messwert, uint8_t cosAlpha){
		
		uint16_t  abstand = 0;		//Variabel erzeugen und initialisieren 
		
		// ?? ihr Programm ...
		
        abstand = abstand * cosAlpha; // 
		abstand = abstand / 100; 	// 
		return abstand;				// Ergebnis zurückliefern,
}
```
in der C-Datei `myFunktions.c`. Wenn Sie die Konstanten A und B verwenden möchten, dann können Sie dies tun, indem Sie einfach an die entsprechende Stelle in Ihrem Quellcode A bzw. B hinschreiben. 

## Grenzen der Formel
Wenn Sie den implementierten Quellcode ausprobieren, werden Sie feststellen, dass Ihre Werte im Bereich zwischen 30 cm und 150 cm sehr gut mit den tatsächlichen Abständen übereinstimmen.
Für den Bereich unter 30 cm und über 150 werden die berechneten Abstände falsch berechnet. Für die unteren Werte lässt sich das leicht anhand der Kurve erklären:
```mermaid
xychart-beta
    title "Digitalwert im Mikrocontroller"
     x-axis "Abstand (cm)" [5,10,15,20,25,30,35,40,45,50,55,60,65,70,75,80,85,90,95,100,105,110,115,120,125,130,135,140,145,150,155,160,165,170]
    y-axis "Digitalwert" 0 --> 1023
    line [477,850,1023,1015,916,808,685,594,522,465,419,380,347,319,294,273,254,237,222,209,197,185,175,166,157,150,142,135,129,123,118,112,108,103]
```
Für Abstände unterhalb 30 cm müssten die digitalen Messwerte immer größer werden, um der implementierten Hyperbel zu entsprechen.

Für die großen Abstände tritt ein anderes Phänomen ein. Ist die Konstante B positiv, kann $U_\mathrm{digital}-B$ gegen Null laufen oder gar negative Werte annehmen. In einem solchen Fall würde eine negative Zahl auf eine vorzeichenlose Zahl geschrieben. Das resultierende Ergebnis ist beliebig.

Wir sehen, dass unser Algorithmus nur in einem definierten Bereich zuverlässige Ergebnisse liefert. Daher müssen wir diesen Bereich einschränken. Nur in diesem eingeschränkten Bereich dürfen wir unsere Linearisierung durchführen. Wenn der digitale Messwert zu groß wird, dann macht es Sinn als Rückgabewert einen Abstand von 0 zurückzugeben. Wenn der digitale Messwert zu klein wird, dann legen wir einen maximalen Abstand fest oder füttern unseren Algorithmus für die Linearisierung mit einem festen minimalen Wert.

Realisieren Sie eine Abfrage der digitalen Messwerte, die dafür sorgt, dass der Algorithmus zur Linearisierung nur dann verwendet wird, wenn die Werte im erlaubten Bereich liegen. Implementieren Sie für beide Randbereiche eine sinnvolle Funktionsrückgabe. 

## Winkelfunktion
Sie werden in der vorbereiteten Funktion für die Linearisierung festgestellt haben, dass vor der Rückgabe des Abstandes eine Verrechnung mit dem Übergabeparameter `cosAlpha` von uns implementiert wurde:
```c
    abstand = abstand * cosAlpha; // 
	abstand = abstand / 100; 	// 
	return abstand;				// Ergebnis 
```
Die beiden Sensoren auf dem Fahrzeug, die den Abstand nach Rechts und Links messen, sind nicht quer ab nach Rechts und Links ausgerichtet, sondern im Winkel von 45 Grad nach vorne. Dies hat mehrere Gründe. Unter anderem kann so das Fahrzeug besser gesteuert werden. Der Abstand, den die Sensoren messen, ist somit nicht der seitliche Abstand zur Wand, sondern der Abstand im Winkel von 45 Grad.

Um den Abstand zur seitlichen Wand zu bestimmen, muss dieser aus dem gemessenen Abstand berechnet werden. Dies kann über die Verrechnung mit dem _Kosinus_ des Winkels Alpha realisiert werden. 
 
![cosalpha](images/cosalpha.svg)

Der _Kosinus_ ist bekanntlich definiert über das Verhältnis von Ankathete zu Hypotenuse:
$$\cos{\alpha} = \frac{\mathrm{Ankathete}}{\mathrm{Hypotenuse}}$$ 
Wir messen mit unserem Sensor die Länge der Hypotenuse, wollen aber die Länge der Ankathete ermitteln. Durch Umstellen des _Kosinus_ erhalten wir
$$\mathrm{Ankathete} = \mathrm{Hypotenuse} \cdot \cos{\alpha}$$ 
Für 45 Grad beträgt dieser 0.7 und damit ist der Abstand zur Wand 0.7 von der Länge des gemessenen Abstandes.

Wir müssen den gemessenen Abstand um 30 % reduzieren, damit wir den tatsächlichen seitlichen Abstand erhalten. Da der Mikrocontroller vorzugsweise mit Ganzzahlen rechnet, führen wir die Berechnung in Prozent aus und teilen anschließend nochmal durch 100. 

Für die drei Sensoren sind Konstanten in der `global.h` Header-Datei definiert:
```c
#define	 SensorWinkelLinks 70 		//Sensorwinkel cosinusAlpha*100
#define	 SensorWinkelRechts 70 		//Sensorwinkel cosinusAlpha*100
#define	 SensorWinkelGeradeaus 100  //Sensorwinkel cosinusAlpha*100
```
Diese werden beim Funktionsaufruf der Funktion für die Linearisierung mit der Funktion übergeben:
```c
abstandlinks = linearisierungAD(messwertL, SensorWinkelLinks); 
abstandrechts = linearisierungAD(messwertR, SensorWinkelRechts); 
abstandvorne  = linearisierungAD(messwertV, SensorWinkelGeradeaus);
```
Dies geschieht in der `CrazyCarMain.c`-Datei. Sollten Sie den Winkel bei der Montage der Sensoren geändert haben, dann müssen Sie für eine korrekte Berechnung der Abstände die Konstanten in der `global.h` entsprechend anpassen.

## Implementierung überprüfen
Final sollten Sie noch die Implementierung überprüfen, indem Sie Ihr Fahrzeug mit dem von Ihnen modifiziertem Programm programmieren.
* Stellen Sie den Programmieradapter auf Datenmodus.
* Verbinden Sie sich mit dem Fahrzeug über das Terminal.
* Starten Sie die Messwertausgabe mit dem Kommando `log `.
* Stellen Sie die Ausgabe der Log-Funktion mit dem Kommando `cm ` um.

Das Terminal gibt Ihnen nun die Berechnungsergebnisse Ihrer Linearisierung aus.  

# Andere Sensoren
Wenn Ihr Fahrzeug mit den Standardsensoren gut durch den Parcours kommt, können Sie sich überlegen, Ihr Fahrzeug durch zusätzliche Sensoren zu tunen.

