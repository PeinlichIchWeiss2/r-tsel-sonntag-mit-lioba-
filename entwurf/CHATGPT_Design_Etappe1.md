# ChatGPT-Anweisungen · Design Etappe 1 („Tatort Hütte 17“)

ChatGPT macht hier **nur die Optik**. Alle Texte stehen fest und dürfen nicht verändert werden.

## Was ChatGPT NICHT macht
- **Foto F3 (Schuhabdruck mit Bankkarte):** Das druckst du direkt aus `etappe1_tatort.html`. Dort stimmt das Größenverhältnis exakt (Sohle 3,42-mal so lang wie die Karte). Ein KI-Bild würde das Rätsel kaputt machen.
- **Notizbuch:** Das schreibst du von Hand in ein echtes kleines Notizbuch. Der Text steht in `etappe1_tatort.html`.

## So gehst du vor
1. Am besten im **selben Chat wie Etappe 2** weitermachen, dann bleibt der Stil gleich. In einem neuen Chat schickst du zuerst Prompt 0.
2. Lass jedes Foto einzeln erzeugen. Druck sie danach zu zweit oder zu dritt auf ein A4-Blatt (zum Beispiel in Word oder Pages nebeneinander einfügen).
3. Prüf jedes Bild mit der **Prüfliste ganz unten**.
4. Ist Text verhunzt: „Der Text ist fehlerhaft. Bitte exakt diesen Text verwenden: …“. Klappt es gar nicht: „Erstelle das als druckfertiges PDF statt als Bild.“

---

## Prompt 0 · Stil (nur wenn neuer Chat)

```
Ich baue ein Krimi-Rätselspiel für eine Freundin. Du gestaltest nur die Optik aller Unterlagen. Alle Texte gebe ich dir exakt vor. Bitte übernimm sie Wort für Wort, Zahl für Zahl, mit korrekten Umlauten. Nichts weglassen, nichts ergänzen, nichts umformulieren.

Einheitlicher Stil für alle Dokumente:
- Echte deutsche Polizei-Ermittlungsakte, Ende 2026, realistisch, nicht comichaft
- Leicht vergilbtes Papier (Beige/Creme), dezente Gebrauchsspuren, Büroklammer- oder Lochungsspuren
- Schrift: Schreibmaschine/Courier für Akteninhalt, klare serifenlose Schrift für Überschriften
- Farben: Dunkelblau als Akzent (Kopfzeilen), Rot nur für Stempel
- Kopfzeile auf jedem Blatt: links „POLIZEI MAYEN · SOKO DOM“, rechts „AZ 17-1205“
- Kein echtes Polizeiwappen, kein Bundesadler, keine echten Logos
- Format A4 hochkant, druckfähig, Text gut lesbar

Bestätige kurz, dann schicke ich dir das erste Dokument.
```

---

## Prompt 1 · Einsatzbericht (erstes Blatt der Akte)

```
Jetzt Etappe 1. Dokument: Einsatzbericht. A4 hochkant im festgelegten Stil.
Oben roter schräger Stempel „EILT“, rechts oben „UMSCHLAG 1 · ETAPPE 1“.
Große Überschrift: TATORT HÜTTE 17

Abschnitt EINSATZBERICHT, Text exakt:
„Samstag, 5. Dezember 2026, 22:06 Uhr. Notruf vom Weihnachtsmarkt am Kölner Dom. In Verkaufshütte 17 liegt der Holzschnitzer Heinrich Brauer (71), erschlagen. Gefunden hat ihn sein Freund Hermann Pütz. Aus dem Regal fehlt Heinrichs wertvollste Figur, der „Goldene Nikolaus“ (vergoldete Holzfigur, 30 cm, Wert ca. 12.000 €).

Die Kölner Kollegen sind am Nikolauswochenende hoffnungslos unterbesetzt. Die Polizei Mayen ermittelt in Amtshilfe. Sie sind Bewerberin für die Sonderkommission „Soko Dom“. Das hier ist Ihr Einstellungstest.“

Abschnitt AUFTRAG, Text exakt:
„Die Kriminaltechnik hat den Tatort gesichert. Werten Sie die Spuren aus:
1. Wann genau wurde Heinrich Brauer erschlagen?
2. Welche Schuhgröße hat der Täter?
3. Wie ist der Täter in die Hütte gekommen und wieder hinaus?
4. Was hat der Täter am Tatort verloren?
Tragen Sie Ihre Ergebnisse ins Tatortprotokoll ein und legen Sie es der Dienststellenleitung vor. Erst dann erhalten Sie die nächste Akte.“

Abschnitt VORLÄUFIGER BEFUND RECHTSMEDIZIN, Text exakt:
„Todesursache: Schlag auf den Hinterkopf mit einem stumpfen, kantigen Gegenstand. Tod sofort eingetreten. Tatwaffe nicht aufgefunden. Genauere Untersuchung folgt.“
```

---

## Prompts 2–7 · Tatortfotos

Erst diesen Rahmen schicken, dann die Fotos einzeln:

```
Jetzt kommen Tatortfotos der Kriminaltechnik. Jeweils ein realistisches Foto, wie mit Blitz bei Nacht aufgenommen, leicht kühl. Unten ein weißer Rand mit Beschriftung im Courier-Stil (z. B. „LICHTBILD F1 · AZ 17-1205“). Keine Leiche zeigen, keine Gewalt, kein Blut. Gelbe nummerierte Spurentafeln aus Plastik wie bei der echten Spurensicherung. Ich schicke dir die Fotos einzeln.
```

**F1 · Übersicht**
```
Foto F1, Beschriftung „LICHTBILD F1 · ÜBERSICHT INNENRAUM“.
Innenraum einer engen Holzhütte auf einem Weihnachtsmarkt, Lichterkette an der Decke. Links eine Werkbank mit Schnitzmessern und halbfertigen Holzfiguren, der Boden ist voller hellem Sägemehl. Vor der Werkbank ein weißer Kreideumriss einer liegenden Person (keine Leiche). Hinten eine Verkaufstheke, dahinter ein Regal mit geschnitzten Holzfiguren (Engel, Krippenfiguren). In der Mitte des Regals eine auffällige Lücke mit einem leeren roten Samtkissen. Unter der Theke eine alte, unauffällige Holzkiste mit eingebranntem Schriftzug „LEHRLING“ und kleinem Zahlenschloss. Der Deckel liegt im Schatten der Theke, man sieht ihn nicht. An der Wand ein leerer Nagel. Verteilt gelbe Spurentafeln mit den Nummern 1 bis 9.
```

**F2 · Wanduhr**
```
Foto F2, Beschriftung „LICHTBILD F2 · SPUR M1 · WANDUHR“.
Eine runde, schlichte Wanduhr mit Holzrahmen liegt auf dem Boden im Sägemehl. Das Glas ist gesprungen. Die AA-Batterie ist herausgesprungen und liegt daneben. Gelbe Spurentafel „1“.
SEHR WICHTIG: Die Zeiger zeigen exakt 22:00 Uhr, also der kurze Stundenzeiger genau auf der 10 und der lange Minutenzeiger genau auf der 12. Nicht 10:10.
```

**F4 · Knebelknopf**
```
Foto F4, Beschriftung „LICHTBILD F4 · SPUR M3 · KNOPF“.
Ein länglicher Knebelknopf aus hellem Holz (wie bei einem Dufflecoat) mit einem abgerissenen Stück brauner Lederschlaufe, in einem durchsichtigen Asservatenbeutel mit weißem Etikett „M3“. Daneben ein kleines Lineal NICHT zeigen. Nur der Beutel auf grauer Unterlage.
```

**F5 · Tür und Verkaufsklappe**
```
Foto F5, Beschriftung „LICHTBILD F5 · SPUREN M5 / M6“.
Zweigeteiltes Bild. Links: Nahaufnahme eines Türschlosses (Zylinderschloss) an einer Holztür, sauber, ohne Kratzer oder Hebelspuren, gelbe Spurentafel „5“. Rechts: Die Verkaufsklappe der Hütte von innen, ein einfacher Metall-Schubriegel ist vorgeschoben und verschließt sie, gelbe Spurentafel „6“.
```

**F6 · Schlüsselbund und Jacke**
```
Foto F6, Beschriftung „LICHTBILD F6 · SPUR M7 · SCHLÜSSEL DES OPFERS“.
Ein Schlüsselbund mit genau drei Schlüsseln in einem durchsichtigen Asservatenbeutel mit Etikett „M7“, an einem Schlüssel ein kleiner runder Anhänger mit der Zahl „17“. Daneben liegt eine dunkelblaue Daunenjacke mit Reißverschluss (keine Knöpfe), die rechte Tasche ist leicht geöffnet.
```

**F7 · Glühweintasse**
```
Foto F7, Beschriftung „LICHTBILD F7 · SPUR M4 · TASSE“.
Eine weihnachtliche Keramiktasse mit dem Aufdruck „Dreikönigswärmer“ steht halb voll mit Glühwein auf einer Holztheke. Gelbe Spurentafel „4“.
```

---

## Prompt 8 · Spurenliste

```
Dokument: Spurenliste der Kriminaltechnik. A4 hochkant im festgelegten Stil, rechts oben „KRIMINALTECHNIK · SPURENLISTE“, Überschrift SPURENLISTE.
Tabelle mit drei Spalten (Nr. | Spur | Bemerkung KTU), Inhalt exakt:

M1 | Wanduhr, am Boden unter dem Nagel | Glas gesprungen, Batterie beim Aufprall herausgesprungen. Zeiger stehen auf 22:00. Uhr ist bei der Tat von der Wand gefallen.
M2 | Schuhabdruck im Sägemehl vor der Werkbank | Vollständiger Sohlenabdruck, grobes Winterprofil. Stammt nicht vom Opfer (Opfer trug Filzpantoffeln). Maßstab war nicht im Koffer. Kollege Weber hat behelfsweise seine Bankkarte danebengelegt. Achtung: Ausdruck nicht maßstabsgetreu! Faustregel: Schuhgröße (EU) ≈ Sohlenlänge in cm × 1,5
M3 | Knebelknopf aus Holz mit abgerissener Lederschlaufe | Lag unter dem Opfer. Opfer trug eine Daunenjacke mit Reißverschluss, ohne Knöpfe.
M4 | Glühweintasse „Dreikönigswärmer“ auf der Theke | Fingerabdrücke ausschließlich vom Opfer. Laut Gabi Hennes (Hütte 18) hat er sie sich gegen 21 Uhr geholt.
M5 | Eingangstür, Zylinderschloss | Keine Kratz- oder Hebelspuren. Laut Zeuge Pütz beim Auffinden zweifach abgeschlossen.
M6 | Verkaufsklappe | Von innen mit Schubriegel verschlossen, Riegel unbeschädigt.
M7 | Schlüsselbund des Opfers | In der rechten Jackentasche des Opfers. Drei Schlüssel: Hütte 17, Wohnung, Transporter.
M8 | Regal hinter der Theke | Leeres Samtkissen, Staubrand. Hier stand der Goldene Nikolaus.
M9 | Holzkiste unter der Theke, Brandzeichen „LEHRLING“ | Mit Zahlenschloss verschlossen. Nicht geöffnet.

Die Zeile M2 bitte vollständig übernehmen, auch die Faustregel. Keine Zeile hervorheben.
```

---

## Prompt 9 · Erstvernehmung Hermann

```
Dokument: Vernehmungsprotokoll. A4 hochkant im festgelegten Stil, rechts oben „ERSTVERNEHMUNG AM TATORT · 22:20 UHR“.
Überschrift: ZEUGE HERMANN PÜTZ (73)
Aussage exakt, in Anführungszeichen:

„Heinrich und ich sitzen jedes Jahr am Samstag vor Nikolaus beim Reibekuchen, Tisch 3. Wir hatten gerade bestellt, da merkt er, dass er die Kasse in der Hütte vergessen hat. ‚Bin gleich zurück, Hermann.‘ Ich hab gewartet und gewartet. Kurz nach zehn bin ich dann rüber.

Die Tür war zu, zweimal abgeschlossen. Ich hab meinen Ersatzschlüssel genommen. Und da lag er. Mein Gott. Die Uhr lag auf dem Boden, alles voller Sägemehl, und im Regal nur noch das leere Kissen. Der Goldene Nikolaus war weg.

Wer so was tut? Fragen Sie mal die feine Grete von Aschen. Die war heute Nachmittag schon wieder da und hat mit ihrem Scheckbuch gewedelt.

Angefasst hab ich nichts. Nur ihn, am Hals, ob da noch was ist. Die alte Lehrlingskiste unter der Theke? Die ist zu, da schaut er seit Jahren nicht mehr rein.“

Darunter klein: „Aufgenommen: KHK Weber. Zeuge stand unter Schock, Vernehmung abgebrochen.“
Kein Foto des Zeugen nötig.
```

---

## Prompt 10 · Tatortprotokoll (Formular zum Ausfüllen)

```
Dokument: Formular zum Ausfüllen. A4 hochkant im festgelegten Stil, rechts oben „VON DER BEWERBERIN AUSZUFÜLLEN“.
Überschrift: TATORTPROTOKOLL
Tabelle mit zwei Spalten „Frage“ und „Ergebnis und Begründung“. Die rechte Spalte leer und mit viel Platz zum Schreiben (je ca. 4 cm hoch). Zeilen:
1. Tatzeit
2. Schuhgröße des Täters
3. Wie kam der Täter rein und raus?
4. Was hat der Täter verloren?
Sonstige Auffälligkeiten
Unten zwei Unterschriftslinien: „Bewerberin: ____________“ und „Geprüft (Dienststellenleitung): ____________“.
Bitte sehr schlicht, damit man gut mit Kuli darauf schreiben kann.
```

---

## Prüfliste nach dem Generieren

- [ ] **F2 Wanduhr:** zeigt **exakt 22:00** (Stundenzeiger auf 10, Minutenzeiger auf 12). Nicht 10:10!
- [ ] **F1:** Lehrlingskiste ist da, aber **unauffällig** (nicht beleuchtet, nicht offen, nichts Goldenes zu sehen). Keine Leiche, nur Kreideumriss. Kein Mantel und keine Mütze irgendwo im Bild.
- [ ] **F4:** Nur der Knopf im Beutel. **Kein Lineal, keine Bankkarte**, sonst Verwirrung mit F3.
- [ ] **F5:** Schloss sauber, Riegel an der Klappe **vorgeschoben**.
- [ ] **F6:** genau **drei** Schlüssel, Jacke mit **Reißverschluss, ohne Knöpfe**.
- [ ] **Spurenliste:** M2 vollständig inkl. „nicht maßstabsgetreu“ und „× 1,5“. M3 „ohne Knöpfe“. M5 „zweifach abgeschlossen“. M6 „von innen“. M7 „in der rechten Jackentasche“.
- [ ] **Hermann:** „zweimal abgeschlossen“, „feine Grete von Aschen“, „Lehrlingskiste … seit Jahren nicht mehr rein“.
- [ ] **Einsatzbericht:** 5. Dezember 2026, 22:06 Uhr, „Tatwaffe nicht aufgefunden“.
- [ ] Überall korrekte Umlaute, kein erfundener Zusatztext.
- [ ] **F3 (aus der HTML-Datei gedruckt):** Bankkarte drauflegen, die Sohle muss etwa 3,4-mal so lang sein wie die Karte.
