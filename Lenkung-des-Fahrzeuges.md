<!--  Lenkung des Fahrzeuges -->

- [Zweipunktregler](#zweipunktregler)
- [Proportionalregler](#proportionalregler)
- [Regelgröße ändern](#regelgröße-ändern)
- [Führungsgröße ändern](#führungsgröße-ändern)


Die Lenkung des Fahrzeuges ist die Kernaufgabe des Projektes. Eigentlich teilt sich die Aufgabe in zwei einfache Abschnitte auf. Auf gerader Stecke soll das Fahrzeug geradeaus fahren und in einer Kurve soll das Fahrzeug in die Richtung der Kurve einschlagen. So weit, so gut, so einfach. Doch gerade die auf dem ersten Blick leichte Aufgabe, das Geradeausfahren, entpuppt sich als die schwierige Teilaufgabe. Der Lenkeinschlag muss nur ein wenig falsch ausgerichtet sein und schon fährt das Fahrzeug nicht mehr geradeaus. Ein einfacher Lösungsansatz ist ab einem zu definierenden Versatz zur Fahrbahnmitte entgegen zu lenken. Diese Art der Regelung nennt man Zweipunktregelung.

# Zweipunktregler

Damit Ihr Fahrzeug innerhalb eines vorgegebenen Korridors geradeaus fährt, müssen sie zuerst festlegen, innerhalb welcher Grenzen das Fahrzeug geradeaus fahren soll. Wir definieren hier einfach zwei Abstände von der rechten Wand: Das Fahrzeug soll in einem Korridor von `30 cm` und `60 cm` von der rechten Wand fahren. Den Regler können wir durch den folgenden Programmcode realisieren:
```c
fahr(18); // Fahrzeug langsam vorwärts fahren lassen

if (abstandrechts < 30) { // Der Abstand zur rechten Wand ist kleiner 30 cm
    servo(-4); // leichter Lenkeinschlag nach links
}
else if (abstandrechts > 60) { // Der Abstand zur rechten Wand ist größer 60 cm
    servo(4); // leichter Lenkeinschlag nach rechts
}
else { // Wenn sich das Fahrzeug innerhalb der Spur aufhält, tritt dieser Fall ein:
    servo(0); // kein Lenkeinschlag
}
```
Der angegebene Quellcode kann probehalber auf das Fahrzeug geladen werden, zum Beispiel in die `void fahren1(void)` der myFunctions.c Datei. Probieren Sie gerne verschiedene Korridore und Lenkeinschläge aus. Auf gerader Strecke sollte Ihr Fahrzeug jetzt schon mal im Zickzack-Kurs entlang einer geraden Strecke fahren können.

Das Fahren im Zickzack-Kurs mutet nicht sonderlich ästhetisch an und ist auch nicht die kürzeste Stecke, die ein Fahrzeug auf einer geraden Strecke zurück legen kann. Somit ist diese Lösung auch nicht die Lösung, mit der das Fahrzeug besonders schnell durch den Parcours kommt. Wenn Sie selbst bereits im Besitz eines Führerscheins sind, dann werden Sie festgestellt haben, dass Sie auch nicht im Zickzack-Kurs durch die Straßen lenken. Sie lenken nur minimal, wenn Sie nur leicht von der gewünschten Spur abgekommen sind und etwas mehr, wenn sie stärker von der gewünschten Spur abgekommen sind. Sie passen Ihren Lenkeinschlag proportional zur Abweichung von der gewünschten Spur an. Sie regeln Ihren Lenkeinschlag proportional. Ein solcher Regler wird Proportionalregler oder auch einfach P-Regler genannt.

# Proportionalregler

Wie bereits im vorigen Kapitel erwähnt, sorgt ein Proportionalregler oder auch P-Regler dafür, dass der Lenkeinschlag proportional von der Abweichung zur gewünschten Spur gewählt wird. Es wird somit ein mathematischer Zusammenhang zwischen dem Lenkeinschlag und der Abweichung zur gewünschten Spur hergestellt. Die Abweichung von der gewünschten Spur wird in der Sprache der Regelungstechniker auch Regelabweichung genannt und üblicherweise mit dem Buchstaben $e$ wie _Error_ gekennzeichnet. Der gewünschte Wert für eine bestimmte Spur wird Sollwert oder auch Führungsgröße genannt und mit dem Buchstaben $w$ gekennzeichnet. Die tatsächliche Spur, der Istwert, wird Regelgröße genannt und mit dem Buchstaben $y$ gekennzeichnet. Mathematisch lässt sich das wie folgt ausdrücken:
$$e = w - y$$
Die Differenz aus Sollwert $w$ und Istwert $y$ oder in der Sprache der Regelungstechniker, die Differenz zwischen Führungsgröße $w$ und Regelgröße $y$, ist die Regelabweichung $e$. Diese Abweichung von der gewünschten Spur müssen wir in einen Lenkeinschlag überführen. Für den Lenkeinschlag haben die Regelungstechniker auch einen eigenen Begriff eingeführt, es ist die Stellgröße $u$. Die Stellgröße $u$ berechnet sich aus der Regelabweichung $e$ über einen proportionalen Faktor $K_p$ zu
$$u = e \cdot K_p$$.
Ok, das waren jetzt zwei Formeln und fünf Variablen. Aber keine Panik, wir lösen das alles auf. Nehmen wir das Beispiel vom Zweipunktregler. Wir wollen uns an der rechten Wand orientieren und versuchen einen konstanten Abstand zur Wand abzufahren. Dieses Mal benötigen wir keinen Korridor, sondern einen einzelnen Sollwert, die Führungsgröße $w$. Nehmen wir einen Abstand von `50 cm`. Unser tatsächlicher Abstand ist der Istwert, der auch Regelgröße $y$ genannt wird. Dieser Messwert wird im Programm in der Variablen `abstandrechts` zur Verfügung gestellt. Somit lässt sich schon die erste Formel komplett im Programm wie folgt abbilden:
```c
e = 50 - abstandrechts;
```
Die Variable $e$ muss noch an geeigneter Stelle im Quellcode deklariert werden:
```c
int16_t ro(void){
int16_t e;
```
Dies machen Sie am besten wie im oben genannten Beispiel, direkt am Anfang der Funktion, in der Sie den Regler implementieren.

Fehlt nur noch die zweite Formel. Hier wird die eben berechnete Regelabweichung $e$ mit dem Proportionalfaktor $K_p$ multipliziert. Wenn dieser Faktor gleich $1$ ist, dann wird bei einer Abweichung von 1 cm ein Lenkeinschlag von `servo(1)` vorgenommen. Zur Erinnerung, ein Lenkeinschlag von `servo(10)` entspricht einem Volleinschlag. Wenn der Proportionalfaktor $K_p$ gleich $2$ ist, dann wird bei einer Abweichung von 1 cm ein Lenkeinschlag von `servo(2)` vorgenommen. Wollen wir einen Lenkeinschlag erst bei einer Abweichung von 2 cm, so müssen wir einen Proportionalfaktor $K_p$ kleiner 1 wählen. Das könnten wir leicht realisieren, jedoch arbeitet der Mikrocontroller vorzugsweise mit ganzen Zahlen. Würden wir eine Multiplikation mit einer Kommazahl (Dezimalzahl) wählen, würden wir den Mikrocontroller mit einer aufwendigen Berechnung beauftragen. Hier gibt es eine elegantere Methode.

Um ein Proportionalfaktor $K_p$ kleiner 1 zu realisieren, multiplizieren wir die Regelabweichung mit einem Bruch, der aus einem ganzzahligen Nenner und einem ganzzahligen Teiler besteht. Besonders einfach tut sich der Mikrocontroller wenn wir als Teiler ganzzahlige vielfache von 2 verwenden: 
```c
u = e * 1 / 2;
```
oder
```c
u = e * 1 / 4;
```
oder
```c
u = e * 3 / 4;
```
Wichtig ist, dass sie erst multiplizieren und dann dividieren, denn der Mikrocontroller rundet immer ab, wenn mit ganzen Zahlen geteilt wird. Dann kann es passieren, dass Sie als Zwischenergebnis eine Null erhalten und diese Null mit dem Nennen multiplizieren und im Ergebnis Null erhalten.

Sie müssen die Berechnung nicht in einer weiteren Variable u speichern. Sie können das Ergebnis direkt auf den Rückgabewert der Funktion geben:
```c
return e * 1 / 4;
```
An dieser Stelle müssen wir noch zu dem Vorzeichen des Proportionalfaktors $K_p$ einen Einwand einbringen. Es ist so, dass positive Zahlen einem Lenkeinschlag nach Rechts zugeordnet sind und negative Zahlen einem Lenkeinschlag nach links. Würden wir in unserem Fall rechts unserer Wunschspur fahren, dann wäre die Regelabweichung nach unserer Formel
$$e = w - y$$
positiv. Wir müssen aber nach links lenken um wieder in die Spur zu kommen. Daher müssen wir das Vorzeichen drehen. Das Erledigen wir wie folgt:
```c
return e * (-1) / 4;
```
Hätten wir eine Implementierung für eine linksorientierten Regler realisiert, dann hätten wir das Vorzeichen nicht drehen müssen.

Final müssen Sie ihren Regler noch aufrufen. Am besten Sie machen dies zum Test in der `fahren2()`-Funktion und direkt als Übergabewert der `servo()`-Funktion, dann müssen Sie das Ergebnis nicht zwischenspeichern:
```c
void fahren2(void){
fahr(18);
servo(ro());
}
```
Probieren Sie den P-Regler an Ihrem Fahrzeug aus. Variieren Sie den Proportionalfaktor $K_p$. Wenn das Fahrzeug stark eiert, dann ist Ihr Faktor zu groß. Wenn das Fahrzeug zu langsam reagiert, dann ist Ihr Faktor zu gering.

Sie können auch testweise die Spur ändern, indem Sie die Führungsgröße $w$ ändern, zum Beispiel in 60 cm Abstand zur rechten Wand. Sie können das Gleiche nochmal mit der linken Wand implementieren. Achten Sie in diesem Fall darauf, dass Sie dann das Vorzeichen des Proportionalfaktors $K_p$ ändern müssen. 

Sie können aber auch eine Spur in Abhängigkeit von beiden Wandabständen wählen. Dies würde zu einer Änderung der Regelgröße führen.

# Regelgröße ändern

In einem Regelkreis ist es möglich, die Regelgröße $y$ zu ändern. Wir wollen uns nicht mehr nur an einer Wand orientieren, sondern mittig der Bahn ausrichten. Hierzu könnten wir den Abstand zur linken und zur rechten Wand auslesen, zusammenaddieren und anschließend durch 2 teilen:
$$d_m = (d_r + d_l) / 2$$
Anschließend könnten wir den berechneten Wert für die Regelung verwenden. Einfacher ist es, einen neuen Bezugspunkt zu wählen, indem wir die Differenz beider Abstände berechnen:
$$d_\Delta = d_l - d_r$$
Dies kommt einer Änderung des Bezugssystems gleich. Für unseren Regelkreis hat die Änderung außerdem eine Auswirkung auf die Führungsgröße $w$. Unser Proportionalfaktor $K_p$ bleibt in unserem Fall unberührt. Dies ist nicht in jedem Fall gegeben, jedoch in diesem Fall. Wir haben für unsere Spur die Mitte der Bahn gewählt, damit ist unsere Regelgröße in dem Moment, an dem das Fahrzeug in der Mitte der Strecke fährt, exakt 0, da in diesem Fall der Abstand zur rechten und zur linken Wand identisch ist. Kommt das Fahrzeug von der Mitte der Bahn ab, wird unsere Regelgröße $y$ ungleich 0. Damit muss unsere Führungsgröße $w = 0$ gesetzt werden

Wir schauen uns unseren Regelkreis noch mal genauer an. Dieses Mal in Form eines Blockschaltbildes:

![regler](images/regler.svg)

Unsere beiden Formeln
$$e = w - y$$
und
$$u = e \cdot K_p$$
finden sich links im Blockdiagramm wieder. Neu im Blockdiagramm ist die _Regelstrecke_ und die _Störgröße_ $d$. Die Störgröße $d$ modelliert Störungen, die auf die Regelstrecke wirken. Die Regelstrecke modelliert die Übersetzung der Stellgröße in die Regelgröße. Sozusagen das Verhalten des Fahrzeuges auf die Stellgröße $u$ und damit auf die Regelgröße $y$. Die Regelstrecke ist das Verhältnis von
$$\frac{y}{u}.$$
Hinter diesem Verhältnis kann eine beliebig komplexe Funktion stehen, die das Verhalten des Fahrzeuges beschreibt. Das Gute ist, dass wir in diesem Projekt diese Funktion nicht auflösen müssen. Wir haben uns im letzten Kapitel einem guten Regelkreis genähert, indem wir den Proportionalfaktor $K_p$ iterativ angepasst haben.

Folgendes müssen wir für unser geändertes Bezugssystem ändern:
* Die Führungsgröße wird zu $w = 0$.
* Die Regelgröße $y$ berechnet sich zu `y = abstandlinks - abstandrechts`.
* Erstellen Sie eine neue Funktion `int16_t mo(void)`, in der Sie den neuen Regler implementieren. Hierzu müssen Sie zuerst einen Prototypen der Funktion in der Headerdatei myFunctions.h erstellen.
* Testen Sie den neuen Regler, ob das Fahrzeug jetzt auch mittig der Fahrbahn fährt.

# Führungsgröße ändern

Im vorherigen Kapitel haben wir gezeigt, dass es möglich ist, die Regelgröße $y$ zu ändern. Wir haben in diesem Zuge unsere Führungsgröße $w$ auf den Wert 0 angepasst, da wir vorhatten, in der Mitte der Bahn zu fahren. Was ist aber, wenn wir etwas ab von der Mitte, ein wenig mehr rechts fahren wollen? Dann können wir das durch die Wahl einer anderen Führungsgröße $w$ angeben. In unserem Beispiel muss die Führungsgröße positiv werden, wenn wir rechts der Mitte fahren wollen. Wenn wir `10 cm` rechts der Mitte fahren wollen, dann muss `w = 10` gesetzt werden. Wenn wir `10 cm` links der Mitte fahren wollen, dann muss `w = -10` gesetzt werden. Hierzu wäre es hilfreich, wenn wir dies durch eine Parameterübergabe an die Regelfunktion übergeben könnten, so müssten wir uns beim Erstellen der Funktion nicht entscheiden, welche Spur wir fahren wollen. Hierzu passen wir unsere Funktion wie folgt an:
```c
uint16_t mo(uint8_t w)
```
Durch unsere Anpassung können wir unsere Wunschführungsgröße als Parameter übergeben. Damit das Konstrukt funktionsfähig ist, müssen wir den Funktionsprototypen noch anpassen. Dies muss in der `myFunktions.h`-Datei geändert werden. Zusätzlich wollen wir die Funktion etwas übersichtlicher gestalten und die Regelparameter als Konstanten beziehungsweise Variablen deklarieren:
```c
uint16_t mo(uint8_t w){
const uint8_t Kpz = 1; // Zähler des Proportionalfaktors Kp
const uint8_t Kpn = 8; // Nenner des Proportionalfaktors Kp
uint16_t y; // Regelgröße
uint16_t u; // Stellgröße
.
.
.
return u;
}
```
Passen Sie Ihre Funktion zur mittigen Orientierung `uint16_t mo(uint8_t w)` so an, dass die Führungsgröße als Parameter verarbeitet wird und die oben angegebenen Konstanten und Variablen verwendet werden. Durch diesen Codierungsstil ist es leichter Ihren Quellcode zu lesen und verstehen. Im gegebenen Beispiel ist gleich ersichtlich, dass ein Proportionalfaktor von $\frac{1}{8}$ implementiert wurde, was im Übrigen nicht der beste Proportionalfaktor für die gegebene Aufgabe ist.

Passen Sie die beiden Funktionen `uint16_t ro(void)` und `uint16_t lo(void)` entsprechend der `uint16_t mo(uint8_t w)`-Funktion an. Wenn Sie alle Kapitel dieser Seite durchgearbeitet haben, dann sollten Sie drei Funktionen für rechts orientiertes, links orientiertes und mittig orientiertes Auslenken mit variabler Führungsgröße implementiert haben. Die implementierten Funktionen können Sie für die weitere Optimierung Ihres Fahrzeuges vorteilhaft einsetzen. Verschiedene Fahrsituationen können durch unterschiedliche Fahrorientierungen gelöst werden. 

