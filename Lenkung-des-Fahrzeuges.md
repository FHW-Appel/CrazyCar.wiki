Die Lenkung des Fahrzeuges ist die Kernaufgabe des Projektes. Eigentlich teilt sich die Aufgabe in zwei einfache Abschnitte auf. Auf gerader Stecke soll das Fahrzeug geradeaus fahren und in einer Kurve soll das Fahrzeug in die Richtung der Kurve einschlagen. So weit, so gut, so einfach. Doch gerade die auf dem ersten Blick leichte Aufgabe, das geradeausfahren entpuppt sich als die schwierige Teilaufgabe. Der Lenkeinschlag muss nur ein wenig falsch ausgerichtet sein und schon fährt das Fahrzeug nicht mehr geradeaus. Ein einfacher Lösungsansatz ist ab einem zu definierenden Versatz zur Fahrbahnmitte entgegen zu lenken. Diese Art der Regelung nennt man Zweipunktregelung.

# Zweipunktregler

Damit Ihr Fahrzeug innerhalb eines vorgegebenen Korridors geradeaus fährt, müssen sie zuerst festlegen innerhalb welcher Grenzen das Fahrzeug geradeaus fahren soll. Wir definieren hier einfach zwei Abstände von der rechten Wand: Das Fahrzeug soll in einem Korridor von `30 cm` und `60 cm` von der rechten Wand fahren. Den Regler können wir durch den folgenden Programmcode realisieren:
```c
fahr(18); // Fahrzeug langsam vorwärts fahren lassen

if (abstandrechts < 30) { // Der Abstand zur rechten Wand ist kleiner 30 cm
    servo(-4); // leichter Lenkeinschlag nach links
}
else if (abstandrechts > 60) { // Der Abstand zur rechten Wand ist gleiner 60 cm
    servo(4); // leichter Lenkeinschlag nach rechts
}
else { // Wenn sich das Fahrzeug innerhalb der Spur aufhält, tritt dieser Fall ein:
    servo(0); // kein Lenkeinschlag
}
```
Der angegebene Quellcode kann probehalber auf das Fahrzeug geladen werden, zum Beispiel in die `void fahren1(void)` der myFunctions.c Datei. Probieren Sie gerne verschiedene Korridore und Lenkeinschläge aus. Auf gerader Strecke sollte Ihr Fahrzeug jetzt schon mal im Zickzack-Kurs entlang einer geraden Strecke fahren können.

Das Fahren im Zickzack-Kurs mutet nicht sonderlich ästhetisch an und ist auch nicht die kürzeste Stecke die ein Fahrzeug auf einer geraden Strecke zurück legen kann. Somit ist diese Lösung auch nicht die Lösung mit der das Fahrzeug besonders schnell durch den Parcours kommt. Wenn Sie selbst bereits im Besitz eines Führerscheins sind, dann werden Sie festgestellt haben, dass Sie auch nicht im Zickzack-Kurs durch die Straßen lenken. Vielmal lenken Sie nur minimal, wenn Sie nur leicht von der gewünschten Spur abgekommen sind und etwas mehr, wenn sie stärker von der gewünschten Spur abgekommen sind. Sie passen Ihren Lenkeinschlag proportional zur Abweichung von der gewünschten Spur an. Sie regeln Ihren Lenkeinschlag proportional. Ein solcher Regler wird Proportionalregler oder auch einfach P-Regler genannt.

# Proportionalregler

