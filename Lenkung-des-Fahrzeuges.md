Die Lenkung des Fahrzeuges ist die Kernaufgabe des Projektes. Eigentlich teilt sich die Aufgabe in zwei einfache Abschnitte auf. Auf gerader Stecke soll das Fahrzeug geradeaus fahren und in einer Kurve soll das Fahrzeug in die Richtung der Kurve einschlagen. So weit, so gut, so einfach. Doch gerade die auf den ersten Blick leichte Aufgabe, das geradeausfahren entpuppt sich als die schwierige Teilaufgabe. Der Lenkeinschlag muss nur ein wenig falsch ausgerichtet sein und schon fährt das Fahrzeug nicht mehr geradeaus. Ein einfacher Lösungsansatz ist ab einem zu definierenden Versatz zur Fahrbahnmitte entgegen zu lenken. Diese Art der Regelung nennt man Zweipunktregelung.

# Zweipunktregler

Damit Ihr Fahrzeug innerhalb eines vorgegebenen Korridors geradeaus fährt müssen sie zuerst festlegen innerhalb welcher Grenzen das Fahrzeug geradeaus fahren soll. Wir definieren hier einfach zwei Abstände von der rechten Wand: Das Fahrzeug soll in einem Korridor von `30 cm` und `60 cm` von der rechten Wand fahren. Den Regler können wir durch den folgenden Programmcode realisieren:
```c
if (abstandrechts < 30) { // Der Abstand zur rechten Wand ist kleiner 30 cm
    servo(-4); // leichter Linkseinschlag
}
else if (abstandrechts > 60) { // Der Abstand zur rechten Wand ist gleiner 60 cm
    servo(4); // leichter Rechtseinschlag
}
else { // Wenn sich das Fahrzeug innerhalb der Spur aufhält, tritt dieser Fall ein
    servo(0); // kein Lenkeinschlag
}
```