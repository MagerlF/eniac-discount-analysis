# Eniac: Lohnen sich Rabatte?

![Produktrabatte bei Eniac](bilder/titelfolie.png)

Zweite Fallstudie aus meiner Weiterbildung zum Data Scientist. Eniac ist ein
Online-Händler für Technik, und im Unternehmen wird gestritten: Die
Marketingleiterin hält Rabatte für den Wachstumstreiber, die Investoren im
Vorstand sehen steigende Bestellzahlen bei fallendem Umsatz und wollen das
Unternehmen im Qualitätssegment sehen. Meine Aufgabe war, den Streit mit Zahlen
zu entscheiden.

Diesmal mit Python statt SQL, weil die Daten deutlich unordentlicher waren.
Eniac ist erfunden, die Präsentation lief vor einem Vorstand, der im Kurs
besetzt war.

[Präsentation als PDF](presentation/eniac-rabattstrategie.pdf)

## Der Befund in drei Sätzen

Der Vorwurf der Investoren lässt sich in den Daten nicht bestätigen. Der
durchschnittliche Bestellwert ist über den Zeitraum um 15 Prozent gestiegen,
nicht gefallen, und zwar bei gleichzeitig höheren Rabatten. Was den Umsatz
tatsächlich treibt, ist nicht die Rabatthöhe, sondern die Saison: Neun Tage
rund um den Black Friday machen 14,5 Prozent des Jahresumsatzes.

![Umsatz rund um den Black Friday 2017](bilder/black_friday.png)

Der 24. November bringt 377.000 Euro an einem einzigen Tag, das 18-fache eines
normalen Tages. Die fünf umsatzstärksten Tage des gesamten Zeitraums liegen
alle in dieser einen Woche.

![Durchschnittlicher Bestellwert je Monat](bilder/bestellwert.png)

Und das ist die Kennzahl, die den Vorwurf entkräftet: Der durchschnittliche
Bestellwert liegt in der zweiten Hälfte des Zeitraums um 15 Prozent höher als
in der ersten — bei gleichzeitig höheren Rabatten.

## Empfehlung

1. **Teure Produkte stärker in den Fokus nehmen.** Produkte über 300 € machen
   13,7 Prozent der Verkäufe aus und bringen 50,7 Prozent des Umsatzes.
   Umgekehrt stehen 43 Prozent der Verkäufe — alles unter 50 € — für gerade
   acht Prozent.

   ![Mittlerer Preis je Produktkategorie](bilder/preisverteilung.png)

2. **Rabatte gezielt statt überall.** 40 Prozent aller Positionen sind
   reduziert, 73 Prozent des Umsatzes stammt aus rabattierten Artikeln. Das ist
   keine Aktion mehr, das ist ein Preisniveau.
3. **Datenerfassung verbessern.** Einkaufspreis, Normalpreis und Aktionspreis
   gehören pro Produkt gespeichert. Erst dann lässt sich rechnen, ob sich ein
   Rabatt lohnt.

## Was in den Daten kaputt war

Das war der größere Teil der Arbeit. Vier CSV-Dateien, rund 400.000 Zeilen, und
in der Fallstudie streiten sich ein Datenbankadministrator und eine
Entwicklerin darüber, wer schuld ist.

**Dubletten.** 21 Prozent der Zeilen waren exakte Wiederholungen. Dieselbe
Bestellposition mit identischer ID stand teils siebenmal da. Die Zahl der
Bestellungen änderte sich beim Entfernen nicht, es waren reine
Mehrfacheintragungen.

**Preise als Text.** Werte wie `2.905.59` oder `29.055.936`. Bei `unit_price`
ließ sich die Regel zurückrechnen: Der erste Punkt ist ein Tausendertrennzeichen.
Geprüft habe ich das an einem MacBook Pro, wo der reparierte Wert exakt dem
hinterlegten Aktionspreis entspricht.

Bei `price` und `promo_price` ging das nicht. Dort ist die Kommaposition nicht
eindeutig: Bei einer Handyhülle müsste durch 10.000 geteilt werden, bei einem
iPad durch 1.000. Derselbe Aufbau, verschiedene Ergebnisse. Diese Zeilen habe
ich entfernt statt zu raten.

**Versandkosten.** Für jede Bestellung habe ich den gezahlten Betrag mit der
Summe der Einzelpositionen verglichen. 28 Prozent stimmen auf den Cent, bei 69
Prozent beträgt die Differenz exakt 3,99, 4,99, 6,99, 9,99 oder 19,99 Euro —
Versandkostenstufen, die in `total_paid` stecken, aber keine eigene Spalte
haben.

**Fehlende Positionen.** Bei den verbleibenden drei Prozent zeigt sich ein
Muster: 856 Bestellungen weichen um exakt 1.159 Euro ab, 509 um 1.329 Euro. Das
sind Produktpreise, keine Versandkosten. Dort fehlt eine Bestellposition.

## Annahmen

Einiges ließ sich nur mit eigenen Festlegungen beantworten.

**Umsatz** heißt bei mir nur `state == "Completed"`. Warenkörbe, offene und
stornierte Bestellungen zählen nicht, weil dort kein Geld geflossen ist.

**Rabatt** ist die Differenz zwischen dem Listenpreis aus der Produkttabelle und
dem tatsächlich gezahlten Stückpreis aus der Bestellposition. Der hinterlegte
Aktionspreis sagt, was angeboten wurde — der Stückpreis sagt, was passiert ist.

**Der März 2017** ist aus allen Zeitvergleichen ausgeschlossen. 163 Bestellungen
gegenüber 1.300 bis 6.300 in jedem anderen Monat, verteilt über alle 31 Tage.
Kein einzelner Ausfalltag, sondern ein durchgehend niedriges Niveau. Das sieht
nach einem Erfassungsproblem aus, nicht nach einem Markteinbruch.

**Der März 2018** endet am 14. und ist deshalb bei Monatsvergleichen draußen.

## Was ich nicht beantworten kann

Ob Rabatte den Umsatz **verursachen**, lässt sich aus 14 Monaten nicht
ableiten. Rabatt und Umsatz sind beide im Weihnachtsgeschäft hoch. Die
Korrelation liegt bei 0,48 — das ist ein Hinweis, kein Beweis.

Genau deshalb steht in der Empfehlung ein kontrollierter Test: ein Quartal lang
eine Kategorie ohne Rabatt führen und mit einer vergleichbaren gegenhalten.

Nebenbei habe ich geprüft, ob die Rabatte überhaupt echt sind, also ob Preise
vor Aktionen angehoben werden. Von 1.171 Produkten, die vor und während der
Black-Friday-Woche verkauft wurden, sind 89,5 Prozent günstiger geworden, im
Median um zehn Prozent. Über das Jahr bleiben die Preise identischer Produkte
flach.

## Was im Repo liegt

    notebooks/      Bereinigung, Qualitätsprüfung und Analyse
    presentation/   Präsentation als PDF
    bilder/         einzelne Folien

Die Rohdaten sind nicht enthalten. Sie stammen aus den internen Systemen des
Unternehmens und sind im Gegensatz zur ersten Fallstudie nicht anonymisiert.
Die Notebooks laden sie beim Ausführen aus der Kursablage.

## Werkzeuge

Python, pandas, seaborn, matplotlib. Gearbeitet in Google Colab und lokal in
VS Code.

## Hintergrund

Teil der Weiterbildung Data Science & AI. Bearbeitet haben wir die Fallstudie zu
dritt und gemeinsam präsentiert. Hier liegt mein Teil: Zeitverlauf,
Saisonalität und Datenqualität.

---

## Kontakt

**LinkedIn:** [florianmagerl](https://linkedin.com/in/florianmagerl)
**GitHub:** [@MagerlF](https://github.com/MagerlF)
**Web:** [magerldigitalsolutions.de](https://magerldigitalsolutions.de)

---

Weitere Fallstudien:
[eniac-ab-test](https://github.com/MagerlF/eniac-ab-test) ·
[magist-case-study](https://github.com/MagerlF/magist-case-study)
