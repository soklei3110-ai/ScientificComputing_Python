Beschreibung
Dieses Python-Programm konvertiert Längeneinheiten mit verschiedenen metrischen Präfixen in ihre Basiswerte (Meter).
Es unterstützt Eingaben über die Kommandozeile oder interaktiv über die Tastatur.

Nutzung
python3 converter.py <Zahl Einheit>
Beispiele: 
python3 converter.py 4 cm
python3 converter.py 13mm
Wenn keine Argumente übergeben werden, fragt das Programm: "Was soll konvertiert werden?"

Hilfeoption
Mit dem Parameter -h wird eine Übersicht der Nutzung und unterstützten Präfixe angezeigt: python3 converter.py -h

Unterstützte Präfixe
| Präfix | Bedeutung | Potenz | Beispiel 
| n      | nano      | 10⁻⁹   | 5 nm → 5×10⁻⁹ m 
| q      | mikro     | 10⁻⁶   | 2 qm → 2×10⁻⁶ m 
| m      | milli     | 10⁻³   | 3 mm → 3×10⁻³ m 
| c      | centi     | 10⁻²   | 4 cm → 4×10⁻² m 
| k      | kilo      | 10³    | 7 km → 7×10³ m 
| M      | mega      | 10⁶    | 1 Mm → 1×10⁶ m 
| G      | giga      | 10⁹    | 2 Gm → 2×10⁹ m 

Funktionsweise
1. Das Programm liest die Eingabe (entweder über sys.argv oder input()).
2. Es trennt Zahl und Einheit automatisch, auch wenn kein Leerzeichen vorhanden ist.
3. Der Präfix wird erkannt und in den entsprechenden Faktor umgerechnet.
4. Das Ergebnis wird in der Basis-Einheit (z. B. Meter) ausgegeben.

Fehlerbehandlung
Wenn ein unbekannter Präfix eingegeben wird, erscheint: "Leider kann diese Einheit nicht umgerechnet werden."
