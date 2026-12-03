# ChatGPT-Anweisungen · Design Etappe 2 („Wer war in Hütte 17?“)

ChatGPT macht hier **nur die Optik**. Alle Texte stehen fest und dürfen nicht verändert werden.

## So gehst du vor
1. Neuer Chat in ChatGPT. Schick zuerst **Prompt 0** (Stil), danach die anderen Prompts einzeln im selben Chat. So bleibt das Design einheitlich.
2. Nach jedem Bild prüfst du es mit der **Prüfliste ganz unten**. Bildgeneratoren verdrehen gerne Zahlen und Umlaute. Eine falsche Uhrzeit macht das Rätsel unlösbar.
3. Ist Text verhunzt, schreib: „Der Text ist fehlerhaft. Bitte exakt diesen Text verwenden: …“ und kopier den Text noch mal rein.
4. Will es partout nicht klappen: „Erstelle das als druckfertiges PDF statt als Bild.“ Das kann ChatGPT auch, und der Text stimmt dann sicher.

---

## Prompt 0 · Stil festlegen (einmal am Anfang)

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

## Prompt 1 · Auftragsblatt

```
Dokument 1: Auftragsblatt. A4 hochkant im festgelegten Stil.
Oben roter schräger Stempel „VERTRAULICH“, darunter rechts „UMSCHLAG 2 · ETAPPE 2“.
Große Überschrift: WER WAR IN HÜTTE 17?

Zwischenüberschrift: AUFTRAG
Text exakt:
„Die Kamera über Hütte 17 hat nichts aufgezeichnet, weil der Kollege in der Leitstelle an Mordoku-Rätsel 38 saß und den Ausfall nicht bemerkt hat. Wir haben stattdessen Zeugen befragt. Die wenigsten hatten eine Uhr im Blick, aber die Domglocken schlagen jede Viertelstunde und gehen exakt.

1. Nehmen Sie Ihr Tatortprotokoll zur Hand. Welche der sechs Personen passen überhaupt zu den Spuren vom Tatort?
2. Wann genau war der Täter in der Hütte?
3. Wer von den Verbliebenen war es? Prüfen Sie jeden: Konnte er zu dieser Zeit in der Hütte sein?
4. Wer hat in seiner Aussage gelogen?

Wenn Sie sich sicher sind: Melden Sie Täter und Begründung persönlich der Dienststellenleitung.“
```

---

## Prompt 2 · Lageplan

**Wichtig:** Lade dazu einen Screenshot der Karte aus `etappe2_spur_durch_den_markt.html` hoch. Ohne Vorlage erfindet ChatGPT andere Wege oder Zahlen.

```
Dokument 2: Lageplan des Sicherheitsdienstes. Ich lade dir die Vorlage als Bild hoch.
Gestalte sie im festgelegten Stil um, als abgegriffener, ausgedruckter Lageplan mit dem Titel „LAGEPLAN · SICHERHEITSDIENST · WEIHNACHTSMARKT AM DOM“. Gerne mit angedeutetem Dom, Rhein und kleinen Markthütten als Deko.

ABER: Die Wege und Zahlen müssen exakt bleiben. Keine Wege hinzufügen, keine weglassen, keine Zahl ändern.

Punkte (Buchstabe im Kreis + Beschriftung):
Z = Haltestelle Dom/Hbf
T = Maronistand Nordseite
I = Domplatte (Straßenmusik)
D = Domtreppe
M = Hüttenzeile (Hütte 17 · 18 · Krippe) – als rotes Quadrat hervorheben
K = Kinderkarussell + Fotobox
R = Reibekuchen
P = Philharmonie / Böll-Platz
L = Alter Markt
U = Heumarkt

Wege mit Gehzeit in Minuten (rote Zahl auf der Linie):
Z–I 3 · Z–T 2 · T–M 3 · I–M 2 · I–D 1 · D–M 1 · D–P 1 · I–P 4 · M–R 2 · M–K 3 · K–R 2 · M–L 5 · P–L 5 · L–U 3

Legende unten: „Rote Zahlen = Gehzeit in Minuten im Marktgedränge“

SEHR WICHTIG: Keine Sperrung, kein Gitter, kein Absperrband, kein Verbotsschild und kein Durchkreuzen irgendwo auf dem Plan, besonders nicht an der Domtreppe. Alle Wege sehen gleich normal aus.
```

---

## Prompt 3 · Zeugenaussagen

```
Dokument 3: Zeugenaussagen. A4 hochkant im festgelegten Stil, Überschrift „ZEUGENAUSSAGEN“.
Fünf Vernehmungs-Notizzettel, gern wie aufgeklebte oder angeheftete Karteikarten, jeweils mit fetter Kopfzeile und Aussage in Anführungszeichen. Texte exakt:

Zeugin 1 · Betreiberin Krippenstand, direkt gegenüber von Hütte 17
„Kurz bevor die Glocken Dreiviertel schlugen, ging einer mit dunkler Mütze in Brauers Hütte. Hat selbst aufgeschlossen, Hände leer. Kurz danach kam der alte Brauer selbst und ging rein. Rausgekommen ist der mit der Mütze, als drüben bei Gabi die große Runde für die Kegeltruppe rausging. Die haben so gegrölt, dass ich hingeguckt hab. Sonst ist da niemand rein oder raus, die Tür hatte ich die ganze Zeit vor der Nase.“

Zeugin 2 · Verkäuferin, Reibekuchenstand
„Die zwei alten Herren an Tisch 3 kenn ich, die kommen jedes Jahr. Der eine ist bald nach der ersten Bestellung weg, irgendwas mit Kasse vergessen. Der mit dem Hut ist geblieben und hat noch zweimal nachbestellt, ich hab’s ihm jedes Mal an den Tisch gebracht.“
(klein darunter: Anlage: Bons Tisch 3 (Beleg C))

Zeugin 3 · Garderobiere, Philharmonie
„Der Security-Mann hat seinen Kontrollgang im Foyer gemacht und ist dann raus. Zurück kam er erst, als der Streit um den vertauschten Mantel losging. Ab halb zehn kamen übrigens alle außen rum über den Böll-Platz rein und haben über das Gitter am Treppenaufgang geschimpft. Die Dame im Kamelhaarmantel hat sich angestellt, als es Dreiviertel schlug, die kenne ich, die kommt immer.“

Zeugin 4 · Mutter, Familie Krämer
„Wir haben mit den Kindern ein Foto mit dem Nikolaus in der Fotobox gemacht. Wir haben extra gewartet: genau beim letzten Glockenschlag um zehn. Die Kinder wollten unbedingt mit Glocken.“
(klein darunter: Anlage: Fotobox-Ausdrucke (Beleg D))

Zeuge 5 · Straßenmusiker, Domplatte
„Ob mir was aufgefallen ist? Kurz nach halb zehn hat mir einer mit dunkler Mütze fünf Euro in den Koffer geworfen und sich ‚Der Mörder ist immer der Gärtner‘ von Reinhard Mey gewünscht. Am Nikolausabend! Gesicht hab ich nicht gesehen, der hatte den Schal bis zur Nase.“

Keine Zeichnungen oder Fotos der Zeugen nötig.
```

Falls das auf einem Blatt zu viel Text wird: „Teile das auf zwei Blätter auf (Zeugen 1–3 und 4–5).“

---

## Prompt 4 · Steckbriefe (6 Stück)

Am besten einzeln oder zwei pro Bild generieren lassen. Erst den Rahmen-Prompt schicken, dann Person für Person.

```
Dokument 4: Steckbriefe der Verdächtigen. Jeweils eine Karteikarte im festgelegten Stil: links ein Polizeifoto (realistisch, frontal, neutraler grauer Hintergrund, erfundene Person, kein Prominenter), rechts die Angaben. Oben Überschrift „VERDÄCHTIGE PERSON Nr. …“. Texte exakt übernehmen. Ich schicke dir jetzt die Personen nacheinander.
```

**Nr. 1 · Gabi Hennes**
```
Nr. 1 · Gabi Hennes
Foto: Frau, 52, kräftig, rote Wangen, Fleecejacke mit Glühweinstand-Schürze, resolut.
Angaben:
Glühweinstand „Dreikönigswärmer“, Hütte 18 · Alter: 52 · Schuhgröße: 38 · Schlüssel zu Hütte 17: nein
Motiv: Seit Jahren Streit mit Heinrich. Hat ihm 8.000 € für seinen Standplatz geboten und wurde abgewiesen.
Aussage: „Ich stand den ganzen Abend an meiner Theke. Samstag vor Nikolaus, da ist die Hölle los.“
```

**Nr. 2 · Dieter Kowalski**
```
Nr. 2 · Dieter Kowalski
Foto: Mann, 45, breit, dunkle Strickmütze, schwarze Security-Jacke mit Aufschrift „SECURITY“ und Funkgerät an der Schulter.
Angaben:
Security S3 · Alter: 45 · Schuhgröße: 44 · Schlüssel zu Hütte 17: ja (Generalschlüssel)
Motiv: Hat sich vor zwei Wochen auffällig nach dem Wert der Figur erkundigt.
Aussage: „Ich war ab halb zehn an der Philharmonie, Foyer und Vorplatz. Bin da rein und raus. Zu Brauers Hütte bin ich nicht.“
```

**Nr. 3 · Lukas Brauer**
```
Nr. 3 · Lukas Brauer
Foto: Mann, 34, kurzer Bart, ohne Mütze, schlichter grauer Pullover, etwas angespannter Blick.
Angaben:
Sohn des Opfers, Holzschnitzer · Alter: 34 · Schuhgröße: 44 · Schlüssel zu Hütte 17: ja (eigener)
Motiv: Will eine eigene Werkstatt eröffnen. Der Vater weigert sich, die Figur zu verkaufen.
Aussage: „Ich hab Papa bis neun beim Aufräumen geholfen. Dann bin ich mit dem Fahrrad heim nach Ehrenfeld, so gegen halb zehn war ich da. Den Rest des Abends lag ich auf dem Sofa, Kopfhörer auf. Mehr war da nicht.“
```

**Nr. 4 · Margarete von Aschen**
```
Nr. 4 · Margarete von Aschen
Foto: elegante Frau, 63, Perlenohrringe, Kamelhaarmantel, kühler Blick.
Angaben:
Kunstsammlerin · Alter: 63 · Schuhgröße: 39 · Schlüssel zu Hütte 17: nein
Motiv: Sammelt Krippenkunst. Hat 8.000 € für den Goldenen Nikolaus geboten und wurde abgewiesen.
Aussage: „Ich war im Konzert in der Philharmonie, danach an der Garderobe. Bitte, dann eben nicht.“
```

**Nr. 5 · Hermann Pütz**
```
Nr. 5 · Hermann Pütz
Foto: alter Mann, 73, gutmütiges Gesicht, Hut (Filzhut), Wollschal, traurige Augen.
Angaben:
Bester Freund des Opfers · Alter: 73 · Schuhgröße: 44 · Schlüssel zu Hütte 17: ja (Ersatzschlüssel „für Notfälle“)
Auffällig: Hat die Leiche gefunden. Heinrich schuldet ihm seit Jahren 5.000 €.
Aussage: „Wir waren beim Reibekuchen. Heinrich ist zurück, weil er die Kasse vergessen hatte. Ich hab gewartet und gewartet. Kurz nach zehn bin ich rüber, und da lag er.“
```

**Nr. 6 · Ferdi Schmitz**
```
Nr. 6 · Ferdi Schmitz („der Markt-Nikolaus“)
Foto: Mann, 58, im Nikolauskostüm (roter Mantel, Bischofsmütze, weißer Rauschebart), müder, etwas mürrischer Blick.
Angaben:
Markt-Nikolaus · Alter: 58 · Schuhgröße: 44 (Nikolausstiefel) · Schlüssel zu Hütte 17: ja (eigener, zieht sich dort um)
Motiv: Heinrich ist Sprecher der Markthändler. Die haben Ferdis Gage dieses Jahr schon wieder gekürzt. „Zwanzig Jahre mach ich das, und jetzt soll ich für ’nen Appel und ’n Ei den Bart tragen.“
Aussage: „Ich hab den ganzen Abend am Kinderkarussell Fotos mit den Kleinen gemacht. Fragen Sie die Fotobox.“
```

---

## Prompt 5 · Beleg A: Kassenjournal Hütte 18

```
Dokument 5: Beleg A. Ein langer Kassenstreifen (Thermopapier, leicht gewellt), mit Büroklammer an ein Aktenblatt geheftet, darauf ein kleiner Zettel „Beleg A · Kassenjournal Dreikönigswärmer, Hütte 18 (Auszug)“.
Inhalt des Kassenstreifens exakt:

DREIKÖNIGSWÄRMER · HÜTTE 18
05.12.2026
21:41  2x Kinderpunsch
21:46  4x Glühwein
21:52  12x Glühwein, 1x Runde Schnaps   Kegelclub „Alle Neune“
21:58  1x Eierpunsch
```

---

## Prompt 6 · Beleg B: Funkprotokoll

```
Dokument 6: Beleg B. Ausgedrucktes Funkprotokoll eines Sicherheitsdienstes als Tabelle (Endlospapier-Look oder Nadeldrucker-Optik), Titel „Funkprotokoll Sicherheitsdienst · Weihnachtsmarkt am Dom · 05.12.2026 · Leitstellenzeit“.
Tabelle mit Spalten Zeit | Kennung | Meldung, exakt:

21:28 | S1 | Sektor T ruhig
21:30 | S2 | Sektor D: Streuwagen kommt nicht durch, Gitter bleibt bis Marktende stehen
21:31 | S3 | Rundgang Sektor M beendet, übernehme Sektor P
21:36 | S3 | Sektor P, Foyer: alles ruhig, gehe raus auf den Vorplatz
21:54 | S3 | Sektor P, Garderobe: Streit um vertauschten Mantel, kläre das
22:06 | Leitstelle | Notruf Sektor M, Hütte 17. Alle Kräfte dorthin

Keine Zeile hervorheben, alle gleich unauffällig.
```

---

## Prompt 7 · Beleg C: Bons Tisch 3

```
Dokument 7: Beleg C. Drei kleine, etwas fettige Bons eines Reibekuchenstands, nebeneinander auf ein Aktenblatt getackert, Zettel „Beleg C · Bons Reibekuchenstand, Tisch 3“.
Bon 1: „Reibekuchen am Dom · Tisch 3 · 05.12.2026 · 21:43 · 2x Reibekuchen mit Apfelmus“
Bon 2: „Reibekuchen am Dom · Tisch 3 · 05.12.2026 · 21:47 · 1x Kakao“
Bon 3: „Reibekuchen am Dom · Tisch 3 · 05.12.2026 · 21:51 · 1x Reibekuchen extra“
```

---

## Prompt 8 · Beleg D: Fotobox-Ausdrucke

```
Dokument 8: Beleg D. Zwei Fotobox-Ausdrucke (Fotostreifen-Look, glänzend) in einer Klarsichthülle mit Zettel „Beleg D · Fotobox am Kinderkarussell“.
Foto 1: Ein Nikolaus (roter Mantel, Bischofsmütze, weißer Bart) mit zwei Kindern auf dem Schoß vor einem Kinderkarussell mit Lichterketten. Aufdruck unten: „Frohe Weihnachten vom Dom! · 05.12.2026 · 21:39“
Foto 2: Derselbe Nikolaus mit einer Familie (Mutter, Vater, zwei Kinder). Aufdruck unten: „Frohe Weihnachten vom Dom! · 05.12.2026 · 21:55“
Auf beiden Ausdrucken ganz unten sehr klein, aber lesbar: „FotoFix 3000 · Gerät 17-B · Systemzeit nicht synchronisiert · Wartung fällig“
Der Nikolaus soll derselbe Mann sein wie im Steckbrief Nr. 6.
```

---

## Prüfliste nach dem Generieren (an diesen Stellen hängt das Rätsel)

- [ ] **Lageplan:** alle 14 Zahlen richtig, vor allem **D–P 1**, **D–M 1**, **I–P 4**, **I–M 2**, **M–K 3**. **Keine** Sperrung an der Treppe eingezeichnet.
- [ ] **Zeugin 1:** „kurz bevor die Glocken **Dreiviertel** schlugen“, „bei **Gabi**“, „**Kegeltruppe**“, „die Tür hatte ich die ganze Zeit vor der Nase“.
- [ ] **Zeugin 2:** „Der **mit dem Hut** ist geblieben“.
- [ ] **Zeugin 3:** „**Gitter am Treppenaufgang**“ und „außen rum über den Böll-Platz“.
- [ ] **Zeugin 4:** „genau beim letzten Glockenschlag **um zehn**“.
- [ ] **Beleg A:** **21:52** Kegelclub „Alle Neune“.
- [ ] **Beleg B:** 21:30 „Gitter bleibt bis Marktende stehen“, 21:36 Vorplatz, **21:54** Garderobe.
- [ ] **Beleg C:** 21:43 · **21:47** · 21:51.
- [ ] **Beleg D:** **21:39** und **21:55**, Kleingedrucktes „Systemzeit nicht synchronisiert“ lesbar.
- [ ] **Steckbriefe:** Schuhgrößen (38 / 44 / 44 / 39 / 44 / 44) und Schlüssel (nein / ja / ja / nein / ja / ja) stimmen. Hermann trägt Hut, Dieter dunkle Mütze, **Lukas ohne Mütze und ohne Dufflecoat** (der Knopf ist sein Beweis in Etappe 4, sonst verrät das Foto zu früh alles).
- [ ] Überall korrekte Umlaute (ä, ö, ü, ß) und kein erfundener Zusatztext.
