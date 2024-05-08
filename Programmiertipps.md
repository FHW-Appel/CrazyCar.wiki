# Grundstuktur
Geben Sie Ihren Programm eine Grundstruktur die Sie nicht verlassen. Achten Sie darauf dass !!!JEDE!!! Bedingung eine else Anweisung aufweist und arbeiten Sie mit else if Konstrukten. Rücken Sie Ihren Code entsprechend ein. Beispiel:

```C
if (Bedingung für das Rückwärtsfahren){
    rückwärts fahren;
    entgegen der Wunschrichtung fahren;
} else if (Bedingung für scharfe Kurve){
    vorwärts fahren;
    voller Lenkeinschlag in gewünschte Richtung;
} else { // Bedingung die eintritt wenn auf der Geraden gefahren werden soll.
    if (Bedingung für das langsam fahren){
        langsam fahren;
        Wunschrichtung;
    } else { // Bedingung die eintritt, wenn schnell gefahren werden soll.
        schnell fahren;
        Wunschrichtung;
    }		
}
```

In dem angegebenen Beispiel wird zwischen drei Fällen unterschieden: _Rückwärtsfahren_, _scharfe Kurve_ und _auf einer Geraden fahren_. Zusätzlich ist die letzte Bedingung noch in zwei Unterbedingungn unterteilt: _langsames fahren_ und _schnelles fahren_. Durch die Verwendung von `else if` Konstrukten wird einerseits verhindert, dass zwei Fälle gleichzeitig eintreten können und andererseits wird ein Prioritätsdekoder realisiert. Im gegebenen Beispiel hat der Fall für das _Rückwärtsfahren_ die höchste Priorität und der Fall für das _schnell fahren_ die niedrigste Priorität. 

Die Einrückung des Quellcodes erleichtert das Lesen des Quellcodes. 

# Teilbedingungen
Eine Bedingung kann mehrerer Teilbedingungen enthalten, die mit `||` (oder) und `&&` (und) verknüpft werden. Bespiel:

```C
if ( (abstandlinks < 30 && getfahr() < 0) || (abstandrechts < 30 && getfahr() < 0) ){
	Das soll passieren wenn die Bedingung erfüllt ist.
} else{
	Das soll passieren wenn die Bedingung nicht erfüllt ist.
}
```

Im gegebenen Beispiel sind je zwei Teilbedingung und-Verknüpft und beide Verknüpfungen sind noch mal oder-Verknüpft. Damit die Gesamtbedingung eintrifft muss
* _abstandlinks_ kleiner 30 sein und das Fahrzeug muss gerade rückwärts fahren.
oder
* _abstandrechts_ kleiner 30 sein und das Fahrzeug muss gerade rückwärts fahren.

# Hardware-Debugger
Konstruieren Sie sich einen eigenen Debugger. Hierzu eignen sich zum Beispiel die LEDs. Kommentieren Sie die LED-Anweisung in der Main-Funktion aus und setzen sie in Ihren Code die LEDs. Bespiel:

```C
ledPB1(0); ledPB2(0); ledPC2(0); ledPC3(0);

if (Bedingung){
	Das soll passieren wenn die Bedingung erfüllt ist.
	ledPB1(1); //Hier kann an der LED überprüft werden, ob die Bedingung eingetroffen ist.
} else{
	Das soll passieren wenn die Bedingung nicht erfüllt ist.
	ledPC3(1); //Hier kann an der LED überprüft werden, ob die Bedingung nicht eingetroffen ist.
}
```
Damit das gezeigte Konstrukt funktioniert, muss in der `int main (void)`-Funktion und in der `void autonomFahren(void)`-Funktion das Setzen der LEDs auskommentiert werden:

```C
int main (void)
{
.
.
if( s4() == 1 ){				// Datenspeichern und Fahrzeug anhalten nach x Sekunden
		//ledPB1(1);					//LED PB1 an
		historyDepthPointer=0; 	//neue Datenaufzeichung
		hspStart=1;					// beginne Speicherung bein naechsten Block
	}
.
.
```

```C
void autonomFahren(void){

	//mod =  Schalterauswertung von s1() und s2() (kann mit einem Kommando überschrieben werden)
	switch(mod){
		case	0:  	//ledPC3(0); ledPC2(0); //nur Terminal Ein- u. Ausgabe
						break;

		case	1:  	//ledPC3(1); ledPC2(0); //Fahrzeug faehrt via Software
						fahren1();
						break;

		case	2:  	//ledPC3(0); ledPC2(1); //Fahrzeug faehrt via Software
						fahren2();
						break;
		
		case	3:  	//ledPC3(0); ledPC2(1); //Fahrzeug faehrt via Software
						fahren3();
						break;

		case	9:  	//ledPC2_flash(100); ledPC3_flash(100,0);	 //Fahrzeug Stopp
						fahr(0);
						hspStart=0;					//keine Datenaufzeichung ins EEPROM						
						abtastzeitMAX=0;			//Zyklusmessung zurücksetzen
						historyDepthPointer=0; 	//neue Datenaufzeichung
						break;

		default: 	//ledPC2_flash(30); ledPC3_flash(30,1); // nichts definiert
						break;
	}
}
```

# Die richtige Spur
Sie können entweder rechtsorientiert Fahren oder linksorientiert fahren. Hierzu werten Sie entweder den Abstandsensor Rechts oder Links aus und regeln ihre Lenkung entsprechend aus. Sie können aber auch beide Sensoren auslesen und miteinander verrechnen, um eine Bestimmte Spur zu fahren.

