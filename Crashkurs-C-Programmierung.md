<!--Titel: Crashkurs C-Programmierung -->
Dieser Crashkurs für C-Programmierung beleuchtet die Besonderheiten des Projekts Crazy Car und dient gleichzeitig als Einführung in die Struktur des Crazy Car Basisprogramms.

# Ausdrücke

Ein Ausdruck ist eine Kombination aus Zahlen, Buchstaben oder Symbolen, die zusammen einen Wert ergeben. In der Programmiersprache C können Ausdrücke einfache Berechnungen oder komplexe Operationen darstellen.

## Was ist ein Ausdruck?
Ein Ausdruck besteht aus Operanden und Operatoren:
- **Operand**: Das sind die Werte oder Variablen, mit denen gearbeitet wird. Zum Beispiel die Zahl `5` oder eine Variable `x`.
- **Operator**: Das sind die Symbole, die angeben, was mit den Operanden gemacht werden soll. Zum Beispiel `+` für Addition oder `*` für Multiplikation.

### Beispiele für einfache Ausdrücke
```c
4 + 5  // Addiert die Zahlen 4 und 5, ergibt 9
2 * 3  // Multipliziert die Zahlen 2 und 3, ergibt 6
10 - 7 // Subtrahiert 7 von 10, ergibt 3
```

### Variablen in Ausdrücken
Man kann auch Variablen in Ausdrücken verwenden. Variablen sind Platzhalter für Werte, die im Programm definiert werden.
```c
uint8_t a = 5;
uint8_t b = 3;
uint8_t summe = a + b; // Addiert die Werte von a und b, ergibt 8
```

### Zusammengesetzte Ausdrücke
Ausdrücke können auch kombiniert werden, um komplexere Berechnungen durchzuführen.
```c
uint8_t ergebnis = (4 + 5) * 2; // Erst wird 4 + 5 berechnet, dann das Ergebnis mit 2 multipliziert, ergibt 18
```

### Warum sind Ausdrücke wichtig?
Ausdrücke sind die Grundlage für fast alles in der Programmierung. Sie helfen dabei, Berechnungen durchzuführen, Entscheidungen zu treffen und Programme dynamisch zu gestalten.

# Werte ausgeben
<!-- Werte über das Terminal ausgeben -->
In der Programmierung mit Mikrocontrollern oder allgemeiner bei der Programmierung von echter Hardware besteht oft das Problem, dass die Funktionsweise eines Programms nicht oder nur mit großem Aufwand überprüfbar ist. 

Um dieses Problem zu lösen, sind im Crazy Car Grundprogramm sogenannte Hilfsvariablen eingebaut. Das sind spezielle Speicherplätze im Programm, deren Inhalt du dir über die Konsole (das Terminal) anzeigen lassen kannst. So kannst du kontrollieren, was dein Programm gerade macht.

> 🔧 **Versuchsaufbau**
> 
> Verbinde das Crazy Car mit einem PC und öffne eine Terminalverbindung zwischen PC und dem Crazy Car, wie in den Dokumenten *Crazy Car Toolinstallation und erste Schritte* und *Terminal-Programm CrazyCar* sowie auf der Seite [[Terminal Kommandos]] beschrieben ist.
>
> Mit den Befehlen `log` und `log++` kannst du die Hilfsvariablen ausgeben lassen. Überprüfe den Inhalt der Variablen im Terminal.

Wenn du das Programm startest, zeigen die Hilfsvariablen im Terminal wahrscheinlich den Wert 0 an. Das liegt daran, dass sie am Anfang noch nicht verändert wurden. 

Du kannst die Werte der Hilfsvariablen im Programm ändern, indem du ihnen einen neuen Wert zuweist. Das geht mit dem Gleichheitszeichen `=`. Du kannst auch das Ergebnis einer Rechnung (eines Ausdrucks) auf eine Hilfsvariable schreiben.

Um das zu testen, kannst du die folgende Funktion in der Datei `myFunktions.c` verwenden:
```c
void uebung1(void){
    // Hier kannst du Werte zuweisen
}
```
Die Variablen `ausgabe1`, `ausgabe2` und `ausgabe3` stehen dir zur Verfügung. Hier ein Beispiel, wie du einer Variablen einen Wert zuweist:
```c
void uebung1(void){
    ausgabe1 = 5; // Die Zahl 5 wird gespeichert
}
```
Du kannst auch mehrere Variablen gleichzeitig setzen oder Rechnungen verwenden:
```c
void uebung1(void){
    ausgabe1 = 7;
    ausgabe2 = 3 + 4; // Das Ergebnis ist 7
    ausgabe3 = ausgabe1 * 2; // Das Ergebnis ist 14
}
```

> 📋 **Übung**
> 
> Versuche, den Hilfsvariablen Werte zuzuweisen.
> * Weise allen drei Hilfsvariablen unterschiedliche Werte zu und überprüfe das Ergebnis im Terminal. **ACHTUNG**: Hierzu muss, wie im Dokument *Crazy Car Toolinstallation und erste Schritte* beschrieben, zwischen Terminal- und Programmiermodus hin und her geschaltet werden. 
> * Versuche, verschiedene Rechnungen (Ausdrücke) den Hilfsvariablen zuzuweisen und überprüfe das Ergebnis im Terminal.

Zum Abschluss dieser Übung solltest du den Aufruf der Übungsfunktion in der Datei `CrazyCarMain.c` auskommentieren, damit die Implementierung spätere Programmierungen nicht stört. Suche dazu die folgende Zeile:
```c
uebung1();
```
und kommentiere sie so aus:
```c
// uebung1();
```
Der Doppelslash am Anfang sorgt dafür, dass diese Zeile nicht mehr vom Programm ausgeführt wird.

# GPIO ansteuern

GPIO steht für "General Purpose Input/Output". Das bedeutet auf Deutsch: "Allgemeiner Ein- und Ausgang". Mit GPIO-Pins kann ein Mikrocontroller entweder Signale empfangen (Eingang) oder Geräte wie LEDs, Motoren oder Sensoren steuern (Ausgang).

Im Crazy Car kannst du mit GPIO-Pins zum Beispiel LEDs ein- und ausschalten. Das Basisprogramm stellt dir dafür schon fertige Funktionen zur Verfügung:
- `ledPB1(0);`
- `ledPB2(0);`
- `ledPC2(0);`
- `ledPC3(0);`

Mit diesen Funktionen kannst du die LEDs an den jeweiligen Pins steuern. Die Zahl in der Klammer gibt an, ob die LED aus (`0`) oder an (`1`) sein soll.

## Beispiel: Eine LED einschalten
```c
void uebung2(void){
    ledPB1(1); // Schaltet die LED an Pin PB1 ein
}
```

> 📋 **Übung**
>
> Probiere, verschiedene LEDs ein- und auszuschalten:
> * Schalte alle LEDs nacheinander ein.

Zum Abschluss solltest du den Aufruf der Übungsfunktion in der Datei `CrazyCarMain.c` auskommentieren:
```c
// uebung2();
```

# Variablen

Variablen sind Speicherplätze im Programm, in denen Werte abgelegt werden können. Sie sind wichtig, um Daten zu speichern, zu verändern und weiterzugeben.

## Deklaration und Initialisierung
Bevor du eine Variable verwenden kannst, musst du sie **deklarieren**. Das bedeutet, du teilst dem Programm mit, wie die Variable heißt und welchen Typ von Wert sie speichern soll. Wenn du der Variable beim Anlegen gleich einen Wert gibst, nennt man das **Initialisierung**.

**Beispiel:**
```c
int8_t zahl;         // Deklaration: Eine Variable namens 'zahl' vom Typ int8_t
zahl = 5;            // Zuweisung: Der Variable wird der Wert 5 zugewiesen
uint8_t wert = 10;   // Deklaration und Initialisierung in einer Zeile
```

## Datentypen für Mikrocontroller
Mikrocontroller verwenden oft spezielle Datentypen, die genau angeben, wie viele Bits eine Zahl belegt und ob sie Vorzeichen haben kann:
- `uint8_t`: Ganze Zahl, 8 Bit, **u**nsigned (kein Minus), Werte von 0 bis 255
- `int8_t`: Ganze Zahl, 8 Bit, mit Vorzeichen, Werte von -128 bis 127
- `uint16_t`: Ganze Zahl, 16 Bit, unsigned, Werte von 0 bis 65535
- `int16_t`: Ganze Zahl, 16 Bit, mit Vorzeichen, Werte von -32768 bis 32767

Der Typ `void` steht für "kein Wert". Er wird zum Beispiel bei Funktionen verwendet, die keinen Wert zurückgeben.

**Beispiel für void:**
```c
void meineFunktion(void) {
    // Diese Funktion gibt nichts zurück
}
```
## Übung: Überlauf bei Variablen
> 📋 **Übung**
>
> Schreibe eine Funktion, die einer Hilfsvariablen (z.B. `ausgabe1`, Typ `int16_t`) einen Wert zuweist, der größer ist als 32767. Gib den Wert im Terminal aus.
> 
Beispiel:
```c
void uebung3(void) {
    ausgabe1 = 40000; // int16_t kann nur bis 32767 speichern
}
```


Ein Überlauf passiert, wenn eine Variable einen größeren Wert speichern soll, als ihr Typ erlaubt. Dann "springt" der Wert auf den Anfangsbereich zurück oder wird negativ.



> Beobachte im Terminal, welcher Wert tatsächlich angezeigt wird. Probiere auch negative Werte oder Werte, die kleiner als -32768 sind.
> 
> Erkläre, warum der Wert im Terminal nicht dem entspricht, was du zugewiesen hast. Was passiert, wenn du stattdessen `uint16_t` verwendest?

# Entscheidungen

In einem Programm müssen oft Entscheidungen getroffen werden. Das bedeutet, dass das Programm je nach Situation unterschiedliche Dinge tun soll. Dafür gibt es die Anweisungen `if` und `else`.

## if und else
Mit `if` kannst du prüfen, ob eine Bedingung wahr ist. Wenn das der Fall ist, wird der Codeblock nach dem `if` ausgeführt. Mit `else` kannst du angeben, was passieren soll, wenn die Bedingung nicht wahr ist.

**Beispiel:**
```c
if (bedingung) {
    // Dieser Code wird ausgeführt, wenn die Bedingung wahr ist
} else {
    // Dieser Code wird ausgeführt, wenn die Bedingung falsch ist
}
```
### Vergleichsoperatoren

Vergleichsoperatoren werden in Bedingungen (z. B. `if`) verwendet, um zwei Werte zu vergleichen. Das Ergebnis ist entweder wahr (`true`) oder falsch (`false`).

| Operator | Bedeutung                     | Beispiel          | Ergebnis (für x = 5, y = 3) |
|---------:|------------------------------|-------------------|----------------------------:|
| `==`     | gleich                       | `x == y`          | `false`                     |
| `!=`     | ungleich                     | `x != y`          | `true`                      |
| `>`      | größer als                   | `x > y`           | `true`                      |
| `<`      | kleiner als                  | `x < y`           | `false`                     |
| `>=`     | größer oder gleich           | `x >= y`          | `true`                      |
| `<=`     | kleiner oder gleich          | `x <= y`          | `false`                     |

Beispiel in einer Bedingung:
```c
if (messwertL >= 500) {
    // Aktion ausführen, wenn messwertL größer oder gleich 500 ist
}
```

## Übung: LEDs und Abstandssensoren
In dieser Übung verwenden wir die LEDs und die globalen Variablen `messwertL`, `messwertR` und `messwertV`. Diese Variablen enthalten die Messwerte von drei Abstandssensoren und werden automatisch aktualisiert.

Beispiel:
```c
void uebung4(void) {
    if (messwertL > 500) {
        ledPB1(1); // LED an PB1 einschalten
    } else {
        ledPB1(0); // LED an PB1 ausschalten
    }
}
```

> 📋 **Übung**
>
> Schreibe eine Funktion, die die LEDs basierend auf den Messwerten steuert:
> * Wenn `messwertL` größer als 500 ist, soll die LED an `ledPB1` eingeschaltet werden, wie im Beispiel dargestellt.
> * Wenn `messwertR` kleiner als 500 ist, soll die LED an `ledPB2` eingeschaltet werden.
> Teste die Funktion, indem du mit der Hand den vor die Abstandssensoren fährst.

# Bedingungen Verknüpfen
## Bedingungen verknüpfen

Oft müssen mehrere Bedingungen gleichzeitig geprüft werden, z. B. „Sensor A ist groß und Sensor B ist klein“ oder „entweder A oder B ist aktiv“. Dazu verwendet man logische Operatoren:
| Operator | Name     | Bedeutung / Beispiel |
|----------|----------|----------------------|
| `&&`     | UND      | Beide Bedingungen müssen wahr sein. z. B.  <br>  `(a > 0) && (b < 5)` |
| `\|\|`     | ODER     | Mindestens eine Bedingung muss wahr sein. z. B.  <br>  `(a == 1) \|\| (b == 2)` |
| `!`      | NICHT    | Negiert eine Bedingung. z. B.  <br>  `!(a > 5)` |
| `()`     | Klammern | Gruppen Bedingungen und steuern die Auswertungsreihenfolge. z. B.  <br>  `(a > b) && (c < d)` |

Hinweis: Bei den Abstandssensoren gilt hier: ein großer Messwert bedeutet einen kleineren Abstand (Objekt ist näher). 

Beispiele:
```c
if (messwertL > 500 && messwertR > 500) {
    // links und rechts zeigen sehr nahen Abstand
}

if (messwertV > 300 || messwertL > 300) {
    // vorne oder links ist etwas nah
}

if (!(messwertR > 200)) {
    // wenn messwertR nicht sehr groß ist (also nicht sehr nah)
}
```

Achte auf die Lesbarkeit: setze Klammern, wenn Ausdrücke komplex werden:
```c
if ((messwertV > 200 && messwertL > 200) || messwertR > 100) {
    // komplexe Bedingung: vorne UND links sind nah, oder rechts ist nah
}
```

> 📋 **Übung**
> - Implementiere eine Funktion, die folgende Regeln umsetzt:
>   1. Schalte alle LEDs an, wenn vorne, links und rechts sehr nah ist (Wert ist größer 800).
> - Teste die Funktion am Fahrzeug über das Terminal (mit `log`/`log++`) und passe ggf. die Schwellwerte an.
> - Kommentiere nach dem Test den Aufruf `uebung5()` in CrazyCarMain.c aus, damit spätere Programme nicht gestört werden.

# Entscheidungen II
<!--  -->

# Wiederholungen
<!--  -->

# Funktionen und Übergabeparameter
<!--  -->

# Variablen II
<!--  -->

# Die main-Funktion
<!--  -->

# Die Entlosschleife in der main-Funktion
<!--  -->

# Initialisierung
<!--  -->

# Header
<!--  -->

# Globale Variablen
<!--  -->

# Datentypen
<!--  -->

# Klammern
<!--  -->