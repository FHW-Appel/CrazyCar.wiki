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
int a = 5;
int b = 3;
int summe = a + b; // Addiert die Werte von a und b, ergibt 8
```

### Zusammengesetzte Ausdrücke
Ausdrücke können auch kombiniert werden, um komplexere Berechnungen durchzuführen.
```c
int ergebnis = (4 + 5) * 2; // Erst wird 4 + 5 berechnet, dann das Ergebnis mit 2 multipliziert, ergibt 18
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

# Variablen
<!--  -->

# Entscheidungen
<!--  -->

# Wiederholungen
<!--  -->

# Funktionen und Übergabeparameter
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