# Befunde im Ausgangscode und in der DALI-Bibliothek

**Für den Maintainer, getrennt von der RGBW-Erweiterung.** Beim Entwickeln und Testen der RGBW-Erweiterung (Fork `Rangrous86/OFM-Dali`) sind Stellen im bestehenden Code von `OpenKNX/OFM-Dali` und in der Bibliothek `OpenKNX/dali` aufgefallen, die **nicht** aus der RGBW-Erweiterung stammen. Sie sind hier gesammelt, damit sie unabhängig vom RGBW-Pull-Request bewertet werden können.

- **Stand dieser Fassung:** am 29.12.2026 gegen `OpenKNX/OFM-Dali` `v1dev`, Commit `2be0653`, geprüft. Der RGBW-PR (#8) ist seit dem 23.12.2026 enthalten (`e761b91`). „Geprüft am Stand `493201d`“ bei den offenen Punkten nennt die erste Prüfung nach dem Review; die Fehler in Abschnitt 4 sind im Code von `2be0653` unverändert vorhanden. Die Punkte in Abschnitt 5 und 6 wurden dabei nicht einzeln neu geprüft. Behobene Punkte stehen kurz in den Abschnitten 1 bis 3. Die erste Fassung (Basis `a120578`) steht im Fork-Stand [`838280e`](https://github.com/Rangrous86/OFM-Dali/blob/838280eca557df94751789d740f3f65e811e387e/doc/RGBW-Befunde-Ausgangscode.md).
- Gefunden durch Code-Durchsicht (ab 18.11.2026), Hardware-Tests mit zwei DA4-M (RGBW) am `GW-REG1-Dali` (19.–23.11.2026) und den Hardwaretest nach dem Review (20.–22.12.2026, RP2040- und ESP32-Gateway, DA4-M als RGBW, RGB, Tc und DT6; [Testprotokoll, Abschnitt 9](RGBW-Testprotokoll.md#9-überarbeitung-nach-dem-review-rgbw-v2-und-hardwaretest-rp2040esp32)). Befunde zu anderen Treibertypen ohne Test sind aus dem Code abgeleitet.
- Die Nummern G1–G25 und F1–F4 sind dieselben wie im [Testprotokoll](RGBW-Testprotokoll.md); G26–G36 stammen aus dem Hardwaretest und der Code-Durchsicht nach dem Review, G37 aus Issue #16. Begriffe und Kürzel: [README, Abschnitt 12](../README.md#12-begriffe-und-kürzel).
- Orte sind als Funktionsnamen angegeben; Zeilenangaben in älteren Texten beziehen sich auf `a120578`.

## Übersicht

| Gruppe | Nummern |
|---|---|
| In der Bibliothek `OpenKNX/dali` behoben (im Gateway-Projekt noch nicht übernommen) | G1, G2 |
| In `v1dev` inzwischen behoben | G3 (Pegel/Schalten), G4, G5, G7, G8, G10, G14 (Umrechnung), G21 |
| Mit dem RGBW-PR (#8) in `v1dev` behoben (alle Kanaltypen) | G3 (Farbe, nur gleicher Farbtyp), G28, G30 |
| Fehler im Ausgangscode, offen | G6, G9, G11, G12, G13, G16, G22, G23, G24, G25, G26, G29 (Issue #14), G35 (PR #15), G36, G37 (Issue #16) |
| Nur Log, Warnungen, Hinweise | G15, G17, G18, G19, G27, G31, G32, G33, G34 |
| Ideen und Vorschläge | G20, F1, F2, F3, F4 |
| Mögliche Verbesserungen an der RGBW-Erweiterung | Abschnitt 7 (ohne Nummer) |

**Vorgehen:** Die offenen Befunde sind nicht Teil des RGBW-PR. Vorschlag: in eigenen, kleinen PRs bzw. Issues nach Themen beheben (Reihenfolge nach Absprache); G31–G33 betreffen das Geräteprojekt bzw. andere Bibliotheken.

Kurzliste der offenen Punkte:

| # | Thema | betrifft |
|---|---|---|
| G6 | Fehlerobjekt wird nie gesetzt | alle Einzel-EVGs |
| G9 | Relatives Farbdimmen ändert die Farbe nicht | Farbtypen RGB/HSV |
| G11 | Start: toter Code, Gruppen ohne Zustand | alle |
| G12 | `RECALL MIN` mit Antworterwartung | relatives Dimmen |
| G13 | Func-Taste: Zustand/Status nicht nachgeführt | alle, nur wenn Func-Aktion *Alle …* belegt |
| G16 | *Schalten Status* beim Hochdimmen aus Aus erst beim Stopp | alle außer RGBW, mit *Dimmstatus Interval bei relativ* = 0 |
| G22 | Broadcast *Schalten* setzt *Dimmen Status* nicht | alle |
| G23 | HCL-Werte veralten im Modus *Manu* | alle mit HCL |
| G24 | HCL beachtet keine Sperre | alle mit HCL, auch RGBW |
| G25 | Szenen beachten keine Sperre | alle, nur mit Szenen |
| G26 | Geräteinfo: MASK als 102,8 %, Fehlerzeile bei DT8, Schleife blockiert | alle, beim Auslesen der Geräteinfo |
| G29 | Relatives Farbdimmen: Status-Objekte werden überschrieben, falscher DPT (Issue #14) | Farbtypen RGB/HSV |
| G35 | Falscher Status, wenn direkt nach dem relativen Dimmen ein neuer Befehl kommt (PR #15) | alle |
| G36 | Relatives Dimmen direkt nach einer Farbe bricht den Farbwechsel ab | alle Farbtypen (nachgewiesen bei RGBW) |
| G37 | Einschalten mit HCL-Farbtemperatur bricht den Helligkeits-Fade ab (Issue #16) | TW mit HCL |

## 1. Bibliothek `OpenKNX/dali`

**Beide Punkte sind in der Bibliothek behoben** (`OpenKNX/dali`, Commit `4d77720` vom 01.12.2026; am 29.12.2026 geprüft). Das Gateway-Projekt `GW-REG1-Dali`, Branch `v1dev`, verweist in `dependencies.txt` noch auf `b0d8e33` ohne die Korrektur. Die Beschreibung bleibt deshalb stehen.

Sie betreffen **jede** Abfrage an einen Treiber (Pegel, Status, Fehler, Gruppen, Adressierung, Farbe), also alle Kanaltypen und Funktionen.

### G1 – `Master::getResponse` gibt nach dem Löschen die falsche Antwort zurück

- **Wo:** `src/Dali/Master.cpp`, `Master::getResponse(uint32_t ref)`.
- **Was passiert:** Eine Abfrage an einen Treiber bekommt eine Nummer, die Antwort landet in einer Liste (`_responses`). `getResponse` sucht den Eintrag mit `for(auto &r : _responses)`. `r` ist dabei ein **Verweis** auf die Stelle in der Liste, keine Kopie. Ist die Antwort fertig, wird der Eintrag mit `removeResponse(ref)` gelöscht und danach `return r;` ausgeführt. Nach dem Löschen rücken alle folgenden Einträge eine Stelle nach vorn; `r` zeigt dann auf die **nächste** Antwort (oder hinter das Listenende).
- **Folge:** Mit nur einer offenen Abfrage fällt es meist nicht auf (der Speicher enthält noch die alten Werte). Sind **zwei Abfragen gleichzeitig offen**, bekommt die erste die Antwort der zweiten, z. B. übernimmt Kanal A den Pegel von Kanal B, und die Antwort für B ist verloren.
- **Betrifft:** alle Kanaltypen, sobald zwei Abfragen überlappen (z. B. mehrere Kanäle mit zyklischer Pegelabfrage, Fehlerabfrage parallel zur Pegelabfrage).
- **Stand:** behoben in `4d77720` (erst kopieren, dann löschen).

### G2 – `Master::process` löscht Einträge während der Schleife

- **Wo:** `src/Dali/Master.cpp`, `Master::process()`.
- **Was passiert:** Die Funktion läuft mit `for(auto &r : _responses)` über die Liste der offenen Antworten und ruft **innerhalb** der Schleife `removeResponse()` auf (Antwort älter als 100 ms und nicht abgeholt, oder Telegramm nach 10 s nicht gesendet). Das Löschen aus einem `std::vector` während einer Schleife über denselben Vektor ist in C++ nicht erlaubt (undefiniertes Verhalten): Der folgende Eintrag wird übersprungen, am Listenende kann über das Ende hinaus gelesen werden.
- **Folge:** Einzelne Einträge werden in diesem Durchlauf nicht geprüft; im ungünstigen Fall falscher Speicherzugriff. Außerdem: Eine Antwort, die nicht innerhalb von 100 ms nach dem Senden abgeholt wird, wird verworfen. Wer seltener als alle 100 ms nachfragt (z. B. weil die Schleife gerade länger dauert, G18), verliert die Antwort.
- **Betrifft:** alle Treiberabfragen.
- **Stand:** behoben in `4d77720` (Schleife über den Index). Die Grenze von 100 ms ist geblieben.

## 2. In `v1dev` inzwischen behoben

Diese Punkte sind in `v1dev` nicht mehr vorhanden, unabhängig vom RGBW-PR. Die Beschreibung der ersten Fassung steht im Fork-Stand `838280e`.

| # | Thema | Stand in `v1dev` |
|---|---|---|
| G3 | Zustand/Status der Einzelkanäle nach Gruppenbefehl | Gruppen geben Schalten und Pegel an ihre Mitglieder weiter (`setGroupState`). Die Farbe kam mit dem RGBW-PR dazu (Abschnitt 3) |
| G4 | Sperre: fünf Fehler in `koHandleLock` | behoben: Anschalten/Ausschalten, Umrechnung des festen Werts, Parameter der Gruppe, Zustand und Status. Mit dem RGBW-PR nutzt RGBW diese Sperre |
| G5 | Broadcast *Dimmen absolut* rechnet falsch | nutzt `dpt5ToPercent` und `percentToArc` |
| G7 | Treppenhaus: falscher *Dimmen Status* beim Einschalten | keine doppelte Umrechnung mehr |
| G8 | Gruppe: *Rot/Grün/Blau absolut* las für „HCL auf Manu“ den Haken des Einzel-EVGs | behoben am 23.12.2026 (`c33ca61`). In `koHandleColor` sind in einer Logzeile (`AutoConf`) die beiden Parameter noch vertauscht, das betrifft nur die Ausgabe |
| G10 | HSV schreibt V in *Dimmen Status* | nicht mehr vorhanden |
| G14 | Randwerte der Prozent-Umrechnung | `percentToArc` begrenzt auf 1–254; die Anzeige von 255 (MASK) bei der Geräteinfo siehe G26 |
| G21 | Zeiger `currentDimmValue` anfangs nicht gesetzt | im Header mit `&currentStep` vorbelegt |

## 3. Mit dem RGBW-PR behoben (alle Kanaltypen)

Diese Punkte sind mit dem RGBW-PR (#8, `e761b91`) seit dem 23.12.2026 in `v1dev` korrigiert und in der PR-Beschreibung genannt.

### G3 (Farbe) – Farbstatus der Einzelkanäle nach Farbbefehl an die Gruppe

- **Was war:** `v1dev` gibt Schalten und Pegel der Gruppe an die Mitglieder weiter, die Farbe nicht.
- **Im PR:** Nach einem Farbbefehl an eine Gruppe führen Mitglieder mit **demselben** Farbtyp gespeicherte Farbe und Farbstatus nach (RGBW; RGB/HSV mit den Einzelstatus; TW auch aus HCL). Es wird nicht umgerechnet; EVGs mit anderem Farbtyp meldet das Gateway beim Start im Log, die ETS erklärt das Verhalten in einer Kontexthilfe. Getestet RP6–RP10, ES3–ES5.

### G28 – *Rot/Grün/Blau absolut* setzt keine Status-Objekte

- **Wo:** `DaliChannel::koHandleColorAbs`.
- **Was war:** Die Funktion sendet die Farbe an den Treiber, setzt aber weder *RGB Farbe Status* noch den Einzelstatus (*Rot/Grün/Blau Status*); bei Einzel-EVGs und Gruppen. *RGB Farbe* (`handleColorRGB`/`handleColorHSV`) setzt beide.
- **Folge:** Nach einer Änderung über *Rot/Grün/Blau absolut* zeigt eine Visualisierung die alte Farbe; bei Gruppen bekamen auch die Mitglieder keinen neuen Status. Gefunden im Hardwaretest RP8 (21.12.).
- **Im PR:** Status wie bei *RGB Farbe* gesetzt (`f3c3535`), getestet RP8, ES4.

### G30 – ETS: Tippfehler „Einschalten bei rlativ“

- **Wo:** `src/DaliModule.group.templ.xml`, Parameter *Einschalten bei relativ* der Gruppe.
- **Im PR:** korrigiert (`cc48c50`). Wird in der ETS erst mit einer neu erzeugten Applikation sichtbar.

## 4. Fehler im Ausgangscode, offen

### G6 – Fehlerobjekt wird nie gesetzt

- **Wo:** `DaliChannel::loopError`.
- **Was passiert:** Der Kanal fragt einmal pro Minute den Treiberstatus ab und setzt `_errorState` (keine Antwort = Fehler). Direkt danach wird `_errorState` mit dem **aktuellen Wert des Fehlerobjekts** überschrieben (`_errorState = val != 0;`), und das Objekt wird nur gesendet, wenn sich dieser Wert von sich selbst unterscheidet, also nie. Die Antwort auf `QUERY STATUS` (Lampenfehler usw.) wird gar nicht ausgewertet.
- **Folge:** *Fehlerstatus auslesen* = Ja hat keine Wirkung: Das Fehlerobjekt bleibt immer auf seinem Anfangswert, auch wenn ein Treiber nicht antwortet.
- **Betrifft:** alle Einzel-EVGs mit *Fehlerstatus auslesen*.
- **Stand:** offen (geprüft am Stand `493201d`).

### G9 – Relatives Farbdimmen ändert die Farbe nicht

- **Wo:** `DaliChannel::koHandleColorRel` (relatives Dimmen eines Farbkanals) mit `loopDimming`.
- **Was passiert:** Beim Start setzt die Funktion `currentDimmValue = &currentStep`, also auf den **Helligkeitswert** des Kanals, nicht auf den gewählten Farbkanal (`currentColor[…]`). `loopDimming` zählt dann diesen Wert hoch oder runter und sendet über `sendColor()` die **unveränderte** Farbe.
- **Folge:** Relatives Farbdimmen hat keine sichtbare Wirkung auf die Farbe; nebenbei wird der gespeicherte Helligkeitswert verstellt.
- **Betrifft:** Farbtypen mit relativen Farbobjekten (RGB/HSV).
- **Stand:** offen (geprüft am Stand `493201d`, aus dem Code abgeleitet, nicht am Gerät geprüft). Dazu gehört G29 (Status beim relativen Farbdimmen).

### G11 – Start: toter Code, Gruppen ohne Zustand

- **Wo:** `DaliModule::loopInitData`.
- **Was passiert:** `_initDataIndex` wird **vor** der Abfrage `if (_initDataIndex == 0)` erhöht; der Broadcast auf 10 % beim Start wird deshalb nie gesendet (toter Code). Außerdem liest die Funktion beim Start nur die Einzelkanäle aus (Gruppenzugehörigkeit, Pegel), Gruppen bekommen keinen Anfangszustand.
- **Folge:** Nach einem Neustart kennen Gruppen weder Ein/Aus noch Pegel, bis der erste Befehl kommt; ihre Statusobjekte stimmen bis dahin nicht.
- **Betrifft:** alle Kanaltypen (Gruppen).
- **Stand:** offen (geprüft am Stand `493201d`). Ob der 10-%-Broadcast gewollt ist, sollte der Maintainer entscheiden (eher nicht, sonst würden alle Lampen beim Start angehen).

### G12 – `RECALL MIN` mit Antworterwartung

- **Wo:** `DaliChannel::loopDimming` (relatives Dimmen „heller“ aus „aus“).
- **Was passiert:** `daliMaster.sendCommand(…, RECALL_MIN, _isGroup, true)`: Das letzte `true` bedeutet „Antwort erwarten“. `RECALL MIN` ist ein Befehl ohne Antwort.
- **Folge:** Die Bibliothek wartet vergeblich und legt einen Antwort-Eintrag an, der nie abgeholt wird (zusätzliche Last, erhöht das Risiko von G1/G2).
- **Betrifft:** relatives Dimmen bei allen Kanaltypen.
- **Stand:** offen (geprüft am Stand `493201d`).
- **Vorschlag:** letzten Parameter auf `false`.

### G13 – Func-Taste am Gateway: Zustand und Status werden nicht nachgeführt

- **Hintergrund:** Der Func-Taste am Gateway kann man in der ETS drei Aktionen zuweisen: *Func Aktion Klick*, *Doppelklick* und *Langer Klick*. Zur Auswahl stehen *Deaktiviert*, *Alle Einschalten*, *Alle Ausschalten*, *Alle Umschalten*, *Sperren*, *Entsperren* und *Sperre Umschalten*. Ab Werk stehen alle drei auf *Deaktiviert*.
- **Wo:** `DaliModule::handleFunc`. Die Zuordnung zur Taste steht in `DaliModule::setup`.
- **Was passiert:**
  - Bei *Alle Einschalten/Ausschalten/Umschalten* sendet das Gateway einen DALI-Broadcast, `RECALL MAX` oder `OFF`. Die Lampen schalten richtig. Anders als beim KNX-Objekt *Broadcast Schalten* (`koHandleSwitch`) wird danach aber `broadcastGroupState()` nicht aufgerufen. Der interne Zustand der Einzel-EVGs und Gruppen bleibt deshalb alt, und deren *Schalten Status* und *Dimmen Status* werden nicht gesendet.
  - *Alle Umschalten* merkt sich die Richtung in einer eigenen Variable (`_currentToggleState`), die nur die Taste selbst ändert. Wurde vorher über KNX geschaltet, kann der erste Druck in die falsche Richtung gehen, zum Beispiel „Ein“, obwohl schon alles an ist. Dann braucht es einen zweiten Druck.
  - *Alle Einschalten* nutzt immer `RECALL MAX`, also den Maximalwert des Treibers. Die Einschaltwerte Tag/Nacht und HCL werden dabei nicht beachtet.
- **Folge:** Nach Bedienung am Gerät zeigen Visualisierung und Statusobjekte den alten Zustand. Der nächste KNX-Befehl an einen Kanal geht von falschen Werten aus, genauso wie bei G3. Ein Beispiel: Nach *Alle Ausschalten* an der Taste hält sich A0 noch für eingeschaltet.
- **Betrifft:** alle Kanaltypen, aber nur, wenn eine Func-Aktion *Alle …* eingestellt ist. Ab Werk ist das nicht der Fall.
- **Stand:** offen (geprüft am Stand `493201d`).
- **Vorschlag:**
  - Nach dem Broadcast `broadcastGroupState(true/false)` aufrufen, wie bei `koHandleSwitch`.
  - Bei *Alle Einschalten* Status 100 % setzen, passend zu `RECALL MAX`.
  - Für *Umschalten* die Richtung aus dem aktuellen Zustand ableiten, statt sie in einer eigenen Variable zu führen.
- **Hinweis zu *Sperren* (kein Fehler, zur Einordnung; aus dem Code gelesen, nicht am Gerät getestet):**
  - Ist das Gerät gesperrt, verwirft `processInputKo` **alle** eingehenden Telegramme: Einzel-EVGs, Gruppen, HCL-Werte, Broadcast und Tag/Nacht. Sie werden auch nach dem Entsperren nicht nachgeholt. Wird zum Beispiel während der Sperre auf Nacht umgeschaltet, bleibt das Gateway danach auf Tag.
  - Es gibt kein Objekt, das die Sperre meldet. Die LED-Anzeige ist im Code auskommentiert (`info1Led.errorCode()`).
  - Die Sperre wird nicht gespeichert: Nach einem Neustart ist das Gerät wieder entsperrt.
  - Die Func-Taste selbst ist von der Sperre nicht betroffen. *Alle Ein/Aus* an der Taste funktioniert auch im gesperrten Zustand.
  - Diese Sperre des ganzen Geräts ist eine andere als die Sperre je Einzel-EVG oder Gruppe (G4).

### G16 – *Schalten Status* erst beim Dimmstopp

- **Wo:** `DaliChannel::koHandleDimmRel`, `loopDimming`.
- **Was passiert:** Wird eine ausgeschaltete Lampe mit *Dimmen relativ* „heller“ eingeschaltet, geht sie sofort an (`RECALL MIN`). Am Stand `493201d` meldet *Schalten Status* „Ein“ erst mit dem nächsten Dimmstatus: bei *Dimmstatus Interval bei relativ* = 0 (ab Werk) erst nach dem Stopp, sonst nach dem ersten Intervall.
- **Folge:** Während des Hochdimmens zeigen Visualisierungen „Aus“, obwohl die Lampe brennt.
- **Betrifft:** alle Kanaltypen außer RGBW.
- **Stand:** offen (geprüft am Stand `493201d`). Bei RGBW meldet der RGBW-PR „Ein“ sofort beim Einschalten (`koHandleDimmRel`, getestet RP3).
- **Vorschlag:** in `koHandleDimmRel` nach `RECALL MIN` `setSwitchState(true, false)` für alle Kanaltypen aufrufen.

### G22 – Broadcast *Schalten* setzt *Dimmen Status* nicht

- **Wo:** `DaliModule::broadcastGroupState(bool)`.
- **Was passiert:** Nach *Broadcast Schalten* wird bei allen Kanälen und Gruppen nur *Schalten Status* gesetzt, **nicht** *Dimmen Status*; auch der gespeicherte Pegel bleibt stehen.
- **Folge:** Nach *Broadcast Ein* (100 %) bzw. *Aus* zeigt *Dimmen Status* weiter den alten Wert.
- **Betrifft:** alle Kanaltypen.
- **Stand:** offen (gefunden 21.11. im Test BC1, geprüft am Stand `493201d`: `broadcastGroupState(bool)` → `setGroupState` → `setSwitchState(state, false)` setzt keinen Pegel). *Broadcast Dimmen* führt Pegel und Status inzwischen nach. Siehe auch F2 und F3 (Abschnitt 5).

### G23 – HCL-Werte veralten im Modus *Manu*

- **Wo:** `DaliChannel::setHcl`.
- **Was passiert:** Im Modus *Manu* bricht `setHcl` ab, **bevor** der neue Kurvenwert gespeichert wird (`_hclCurrentTemp`, `_hclCurrentBri`). Solange der Kanal auf *Manu* steht, bleiben die gespeicherten Werte auf dem Stand des Wechsels.
- **Folge:** Nach dem Zurückschalten auf *Auto* (z. B. durch *Aus*) nimmt das nächste *Ein* den veralteten Wert, bis zur nächsten vollen Minute. Im Test (22.11., H5): *Ein* um 15:51 mit 3313 K / 41 % vom Stand 15:48, die Kurve stand bei 3273 K / 39 %.
- **Betrifft:** alle Kanaltypen mit HCL.
- **Stand:** offen (geprüft am Stand `493201d`).
- **Vorschlag:** den Kurvenwert vor der Abfrage auf *Manu* speichern.

### G24 – HCL beachtet keine Sperre

- **Wo:** `DaliChannel::setHcl` / `setBrightness` / `setTemperature`.
- **Was passiert:** Steht *HCL anwenden* auf „Auch wenn eingeschaltet ist“ und gilt der Kanal als eingeschaltet, sendet die HCL jede Minute einen Pegel (und ggf. eine Farbtemperatur) an die Lampe, **auch während einer Sperre**.
- **Folge:** Eine gesperrte Lampe ändert trotzdem ihre Helligkeit.
- **Betrifft:** alle Kanaltypen mit HCL, auch RGBW (RGBW nutzt die gemeinsame Sperre, der eigene Zweig ist entfernt).
- **Stand:** offen (geprüft am Stand `493201d`). Die frühere Korrektur im RGBW-Zweig (`v15b`, H6b) ist mit der gemeinsamen Sperre entfallen.
- **Vorschlag:** zusammen mit dem Nachführen beim Entsperren (eigener PR, nach Absprache) für alle Kanaltypen lösen: Während der Sperre nichts an die Lampe senden, den Kurvenwert aber merken.

### G25 – Szenen beachten keine Sperre

- **Wo:** `DaliChannel::koHandleScene` (Szenenobjekt am Einzel-EVG bzw. an der Gruppe) und `DaliModule::koHandleScene` (zentrales Szenenobjekt mit Szenentabelle).
- **Was passiert:** Beide schicken `GO TO SCENE` bzw. beim Lernen `STORE ACTUAL LEVEL IN DTR` und `STORE DTR AS SCENE`, ohne die Sperre (`currentIsLocked`) zu prüfen. Alle anderen Befehle am Kanal (*Schalten*, *Dimmen*, *Farbe*) werden bei Sperre verworfen.
- **Folge:** Ein gesperrter Einzel-EVG oder eine gesperrte Gruppe fährt bei einem Szenenabruf trotzdem die Szene an. Was beim Entsperren passiert, hängt von *Verhalten bei Entsperren* ab: Bei *Keine Änderung* bleibt die Szene stehen, bei *Anschalten*, *Ausschalten* oder *Fester Wert* wird sie überschrieben. Der Status zeigt die Szene in keinem Fall (siehe F4).
- **Betrifft:** alle Kanaltypen, nur wenn Szenen genutzt werden.
- **Stand:** offen (gefunden 29.11. beim Durchsehen des Szenen-Codes, geprüft am Stand `493201d`).
- **Vorschlag:** Szenenobjekt am Kanal bzw. an der Gruppe bei Sperre verwerfen, wie die anderen Befehle. Beim zentralen Szenenobjekt geht das nur für Einzeladresse und Gruppe; bei Broadcast und bei DALI-Gruppen, in denen gesperrte Kanäle liegen, kann das Gateway einzelne Treiber nicht ausnehmen. Dort müsste die Sperre dokumentiert oder die Szene mit F4 über die normale Ansteuerung ausgeführt werden.

### G26 – Geräteinfo: Anzeige von MASK, Fehlerzeile bei DT8, Schleife blockiert

- **Wo:** Auslesen der Geräteinfo und des Herstellers (`493201d`), ausgelöst über die ETS.
- **Was passiert:**
  1. Szenenwerte, *Power On Level* und *System Failure Level* mit dem Wert 255 (MASK, „nicht belegt“) werden in Prozent umgerechnet und als **102,8 %** angezeigt.
  2. Die Abfrage der Dimmkurve (ein DT6-Befehl) beantworten DT8-Farbtreiber nicht; das Log zeigt dann `Got no response from channel N` als **Fehler** (rot), danach `not supported by this gear`.
  3. Das Auslesen blockiert die Schleife etwa 1 s (`The loop took longer than usual (943 ms)`).
- **Folge:** Nur Anzeige und Log; während des Auslesens werden andere Aufgaben (z. B. Telegramme, Antworten, G2) verzögert.
- **Betrifft:** alle Treiber, beim Auslesen der Geräteinfo.
- **Stand:** offen (beobachtet am 20.12. am RP2040 mit fünf DA4-M).
- **Vorschlag:** 255 als „nicht belegt“ anzeigen; ausbleibende Antwort auf die Dimmkurve bei DT8 nicht als Fehler loggen (oder die Abfrage bei DT8 auslassen); das Auslesen über mehrere Schleifendurchläufe verteilen.

### G29 – Relatives Farbdimmen: Status-Objekte werden überschrieben, falscher DPT

- **Wo:** `DaliChannel::updateCurrentDimmValue`, Zweig `DimmType::Color`.
- **Was passiert:** `GroupObject& ko = knx.getGroupObject(…rgb_state…)` und danach `ko = knx.getGroupObject(…red_state…)` usw. Die zweite Zeile setzt nicht den Verweis neu, sondern **kopiert** das Rot-Objekt in den Tabelleneintrag des RGB-Status-Objekts (die implizite Kopierzuweisung von `GroupObject` existiert; nur der Kopierkonstruktor ist gelöscht). Am Ende steht im Eintrag des RGB-Status das Blau-Objekt. Zusätzlich wird mit `Dpt(5, 1)` statt `Dpt(5, 4)` geschrieben.
- **Folge:** Nach einem relativen Farbdimmen ist das RGB-Status-Objekt mit der Gruppenadresse von *Blau Status* verbunden; 3 Byte werden in einen 1-Byte-Puffer geschrieben (Speicherüberlauf). Die Einzelwerte werden wie Prozent statt als Rohwert umgerechnet.
- **Betrifft:** Farbtypen RGB/HSV mit relativen Farbobjekten (zusammen mit G9).
- **Stand:** offen (Codeprüfung 19.12., im Nachbau bestätigt), gemeldet als Issue #14.
- **Vorschlag:** je Objekt einen eigenen Verweis bzw. `sendKoStateOnChange` wie in `handleColorRGB` verwenden, Einzelwerte mit `Dpt(5, 4)`.

### G35 – Falscher Status, wenn direkt nach dem relativen Dimmen ein neuer Befehl kommt

- **Wo:** `DaliChannel::loopDimming` (Endabfrage), `loopQueryLevel`, `setDimmState`, `setGroupState`.
- **Was passiert:** Etwa 200 ms nach dem letzten `UP`/`DOWN` fragt das Gateway den Endpegel ab (`_dimmFinalQuery`). Kommt vorher ein neuer Befehl (*Aus*, *Ein*, *Dimmen absolut*, Sperre), bleibt die Abfrage bestehen.
- **Folge:** Der Treiber antwortet mit einem Pegel mitten aus dem neuen Fade. Der Status meldet z. B. „Ein, 15 %“ und bleibt so stehen, obwohl die Lampe aus ist. Das Zeitfenster ist rund 0,2 s nach dem Loslassen.
- **Betrifft:** alle Kanaltypen, Einzel-EVG und Gruppen. Am Gerät mit RGBW gezeigt (ES7b, 22.12.); für DT6 im Nachbau am PC: 40 von 88 Fällen falsch, mit der Korrektur keiner.
- **Stand:** offen, Korrektur in PR #15 (`ab5607c`). Ein neuer Pegelbefehl verwirft die Endabfrage, eine Antwort, die schon unterwegs ist, wird ignoriert (`dropLevelQuery()`); die regelmäßige Abfrage wartet, bis die Endabfrage durch ist. Getestet mit RGBW (ES7b) und RGB (ES8d).
- **Nicht abgedeckt:** eine Szene direkt nach dem Dimmen; dort kennt das Gateway den neuen Pegel nicht (F4).

### G36 – Relatives Dimmen direkt nach einer Farbe bricht den Farbwechsel ab

- **Wo:** Farbe mit `ACTIVATE` (`sendColorAsRGB`, `sendColorAsRGBW`, `setTemperature`, `sendColorAsXY`) bzw. als temporäre Farbe mit `DAPC`, danach `loopDimming`.
- **Was passiert:** `UP`/`DOWN` brechen einen laufenden Farb-Fade im Treiber ab (Testprotokoll B25). Nach dem Dimmen wird nur der Pegel abgefragt, die Farbe nicht noch einmal gesendet.
- **Folge:** Kommt *Heller*/*Dunkler* kurz nach einer Farbe, kann die Lampe in der alten Farbe bleiben, während der Status die neue meldet, bis wieder eine Farbe oder *Ein* kommt.
- **Betrifft:** alle Farbtypen. Nachgewiesen bei RGBW, Einzel-EVG und Gruppe (ES6a–c); bei RGB, HSV, TW und xyY aus dem Code abgeleitet, **nicht getestet**.
- **Stand:** offen. Im RGBW-PR nach Absprache als bekannte Einschränkung beschrieben, eine Lösung wird im neuen Jahr besprochen (auch im Zusammenhang mit virtuellen EVGs im Gateway).
- **Möglicher Weg:** nach dem relativen Dimmen die gespeicherte Farbe einmal nachsenden, unmittelbar vor der Endabfrage; nicht nach Szene oder Broadcast und nicht, wenn direkt ein anderer Befehl folgt. Für RGBW war das im Zwischenstand `6ee8b33` (Fork, Branch `rgbw-pr-v2`) umgesetzt und getestet (ES6, ES7).
- **Aufwand, gemessen am ESP32:** RAM 71.232 Byte mit und 70.912 Byte ohne Nachsenden, also 320 Byte (4 Byte je Kanal bzw. Gruppe, 0,1 % des RAM). Kein zusätzlicher Timer; auf dem DALI-Bus einmalig etwa 0,3 s bei RGBW. Für einen PR neu messen (nur Nachsenden an/aus, auch RP2040).

### G37 – Einschalten mit HCL-Farbtemperatur bricht den Helligkeits-Fade ab

- **Wo:** `DaliChannel::handleSwitchNormal` und `handleSwitchStaircase`, mit `setTemperature`.
- **Was passiert:** Beim Einschalten mit HCL sendet das Gateway erst den Pegel (`DAPC`) und danach die Farbtemperatur mit `ACTIVATE`. Beides startet einen Fade, der Treiber kann aber nur einen ausführen (Testprotokoll B1, B13). Der zweite bricht den ersten ab.
- **Folge:** Die Lampe bleibt fast dunkel stehen, der Status meldet den vollen Wert.
- **Nachgewiesen:** gemeldet in Issue #16 mit einem eldoLED (Fade 0,7 s, `ACTIVATE` nach 161 ms, Pegel 50 statt 234). Am 26.12.2026 mit einem DA4-M (Tc, Gruppe mit HCL, Fade 1,0 s) nachgestellt: `ACTIVATE` nach 170 ms, Pegel 45 (0,33 %) statt 254, Status 100 %.
- **Betrifft:** Farbtyp TW mit HCL-Farbtemperatur, Einzel-EVG und Gruppen. Aus dem Code abgeleitet, nicht getestet: dieselbe Ursache bei einer Kurve mit Farbtemperatur **und** Helligkeit („auch wenn eingeschaltet“, jede Minute beide Befehle nacheinander) und bei einer Farbtemperatur während eines laufenden Fades.
- **Stand:** offen. RGBW ist nicht betroffen (temporäre Farbe und Pegel in einem Fade).
- **Vorschlag:** Reihenfolge ändern: erst die Farbtemperatur als temporären Wert ohne `ACTIVATE`, direkt danach der Pegel, wie bei RGBW. Setzt die automatische Aktivierung im Treiber voraus. So auch im Issue besprochen; am DA4-M mit TW noch nicht getestet.

## 5. Nur Log, Warnungen, Hinweise

### G15 – Compiler-Warnungen

Vergleich von `size_t`/`uint32_t` mit `-1` (z. B. `getResponseIndex`, Rückgabewert `-1` in einem vorzeichenlosen Typ), unpassende Formatbreiten in `logDebugP`. Harmlos, aber verdecken neue Warnungen.

### G17 – „unhandled KO: 1“ bei jedem Heartbeat

`DaliModule::processInputKo` meldet für jedes Objekt, das es nicht selbst behandelt, `Dali: unhandled KO: n` im Debug-Log, also auch beim *In Betrieb*-Telegramm (Objekt 1) alle 5 Minuten und bei der Uhrzeit (Objekt 4). Nur Log, kein Fehler; macht das Log aber unübersichtlich. Vorschlag: Objekte des OpenKNX-Kerns nicht melden.

### G18 – „loop took longer than usual“

Warnung des OpenKNX-Kerns, z. B. 171 ms beim Start. Nur Log; zusammen mit G2 (Antworten nach 100 ms verworfen) aber ein Hinweis, dass lange Schleifen Antworten kosten können. Beim Auslesen der Geräteinfo blockiert die Schleife etwa 1 s (G26).

### G19 – KNX-Speicher fast voll

Im Parameterspeicher (`KNX_FLASH`) sind nur noch 63 Byte frei (RP2040-Build am 21.12.2026 mit `rgbw-v2`, unverändert). Vor neuen ETS-Parametern (z. B. G20, F3, F4) prüfen; ggf. Speicherbereich vergrößern.

### G27 – Relatives Dimmen: sichtbare Stufen

Beim relativen Dimmen eines DA4-M (RGBW) sind Stufen zu sehen. Das Log zeigt Sprünge von etwa 9 DALI-Stufen alle 0,2 s (wiederholte `UP`/`DOWN`-Befehle mit der Fade Rate 44,7 Stufen/s, dazwischen Pegelabfragen). Die Funktion ist sonst richtig (RP3). **Vorschlag:** feinere oder weichere Übergänge, z. B. höhere Fade Rate, kleinere Schritte je Befehl oder eine `DAPC`-Rampe mit Fade-Zeit. Nicht RGBW-spezifisch.

### G31 – ESP32: Erstbuild von `dali-iot-gateway` und Bibliotheksstand

- Der erste Build von `develop_REG1_LAN_TP_DALI` schlägt fehl (`file_index_html.h: No such file or directory`): `scripts/minimize.py` erzeugt die Dateien in `lib/dali-iot-gateway/include/`, aber erst nachdem PlatformIO die Include-Pfade bestimmt hat; existierte der Ordner vorher nicht, wird er nicht durchsucht. Ein zweiter Build läuft durch.
- `dependencies.txt` legt `dali-iot-gateway` auf `28fe6a1` fest. Neuere Stände (ab `91e31b4`) binden bei `IOT_GW_USE_WEBUI` `webassets.h` ein, das die verwendete `OFM-Network` (`80ff145`) nicht erzeugt.
- **Vorschlag:** den Ordner `include` in `minimize.py` vor dem Build anlegen (oder im Repository vorhalten); `dependencies.txt` und `OFM-Network` aufeinander abstimmen.

### G32 – ESP32: jedes DALI-Telegramm im Log

`IotGateway::sendRawWebsocket` (`dali-iot-gateway`) gibt jedes DALI-Telegramm mit `printf("Sending websocket message: …")` auf die serielle Konsole aus, auch im aktuellen Stand der Bibliothek. Das Log wird dadurch sehr voll. **Vorschlag:** Ausgabe nur im Debug-Modus oder abschaltbar.

### G33 – ESP32: Meldungen beim Start, freier Arbeitsspeicher

- Beim Start fünfmal `gpio_pullup_en(78): GPIO number error (input-only pad has no internal PU)`: ein Pin ohne internen Pull-up wird mit Pull-up eingerichtet (Hardware-Konfiguration bzw. Common).
- `Free stack size: Loop0: 0 bytes` in der Geräteinformation vor der Konfiguration, danach 4460 Byte.
- Freier Arbeitsspeicher nach dem Laden der Konfiguration 65,7 KiB (vorher 170 KiB). Nur Hinweis.

### G34 – `setSwitchState` mit Schaltbefehl rechnet den Einschaltwert doppelt um

`DaliChannel::setSwitchState(value, isSwitchCommand = true)` setzt bei „Ein“ `percentToArc(_onDay/_onNight)`; `_onDay`/`_onNight` sind aber schon DALI-Pegel (wie bei G7). Derzeit ruft keine Stelle den Zweig mit `isSwitchCommand = true` und „Ein“ auf, daher ohne Folge. **Vorschlag:** Umrechnung entfernen oder den Zweig entfernen.

## 6. Ideen und Vorschläge

### G20 – Idee: einstellbare Dimmkurve

Das Gateway rechnet *Prozent* fest mit der logarithmischen DALI-Standardkurve (`DaliHelper::percentToArc`/`arcToPercent`; 1 % → 85, 20 % → 195, 50 % → 229, 100 % → 254). Vorschlag: ein allgemeiner ETS-Parameter „DALI logarithmisch (Standard)“ / „wahrnehmungsgleich“ (z. B. nach CIE L*: 10 % → 90, 50 % → 192). Die vier Funktionen in `DaliHelper.cpp` bekämen einen Modus; alle Stellen laufen schon über diese Funktionen (außer G5). Der Standard muss die heutige Kurve bleiben; braucht freie Bits (G19) und eine neue ETS-Version. Nicht RGBW-spezifisch. Hinweis: `v1dev` liest inzwischen bei der Geräteinfo die im Treiber eingestellte Dimmkurve aus (`493201d`); das ist etwas anderes als die Umrechnung im Gateway.

### F1 – Vorschlag: Broadcast mit Rückkehr in den vorherigen Zustand

Im RGBW-PR gab es zunächst *Broadcast – Zurück* (nur für RGBW): Es stellte nach einem vorübergehenden Broadcast den gespeicherten Zustand der Gruppen und Kanäle wieder her. Nach dem Review ist *Zurück* aus dem PR entfernt. **Vorschlag:** die Rückkehr nach einem vorübergehenden Broadcast für **alle** Kanaltypen als eigenes Thema aufgreifen (zusammen mit F2 und F3); die frühere RGBW-Umsetzung (`rgbwRestore`/`rgbwSendState`, Fork-Stand `838280e`) kann als Vorlage dienen.

### F2 – Vorschlag: normaler Broadcast lässt den gespeicherten Zustand stehen

Heute überschreiben *Broadcast Schalten* und *Dimmen* den gespeicherten Zustand aller Kanäle; eine Rückkehr in den vorherigen Zustand (F1) ist danach nicht mehr möglich. Würde der Broadcast den gespeicherten Zustand stehen lassen, ginge die Rückkehr auch nach „Alarm alles an“. Das ändert das Verhalten aller Typen (Status würde beim Broadcast nicht mehr nachgeführt). **Vorschlag:** *Broadcast Schalten* und *Dimmen* als vorübergehenden Zustand behandeln, wie *Broadcast – Farbe RGBW*.

### F3 – Vorschlag: Broadcast insgesamt überarbeiten

Heute verhalten sich die Broadcast-Objekte unterschiedlich:
- *Schalten* setzt Ein/Aus aller Kanäle und Gruppen, aber nicht *Dimmen Status* (G22).
- *Dimmen* setzt Pegel und Status aller Kanäle und Gruppen, mit eigener, fehlerhafter Umrechnung (G5).
- *Farbe RGBW* setzt **nichts** und sendet keinen Status (vorübergehender Zustand).

Bei gemischten Anlagen (RGBW mit normalen Dimm- oder Schalttreibern) wirkt der Pegel von *Broadcast – Farbe RGBW* auf **alle** Treiber; ihr Status zeigt danach den alten Wert.

**Anwendungsfall:** Alarm- oder Blinklicht mit Rückkehr in den vorherigen Zustand, heute nur eingeschränkt mit *Broadcast – Farbe RGBW* (z. B. Rot 100 % und „alles 0“ im Wechsel), eine Rückkehr gibt es nicht mehr (F1). Mit *Broadcast Dimmen* wäre derselbe Alarm auch für normale Dimmtreiber möglich, wenn es wie *Farbe RGBW* arbeitet.

**Umsetzungsidee (wie bei RGBW):** Broadcast-Befehle als vorübergehenden Zustand behandeln, also kein Status und kein Überschreiben des gespeicherten Zustands; eine Rückkehr (F1) sendet für alle Kanaltypen den gespeicherten Zustand der Gruppen und der Kanäle ohne Gruppe erneut. Reine Schalttreiber können nur Ein/Aus. Nicht getestet (keine anderen Treibertypen vorhanden); Grundlage sind die RGBW-Tests. Zusammen mit F1, F2 und G22 entscheiden (G5 ist in `v1dev` behoben).

### F4 – Vorschlag: Szenen insgesamt überarbeiten

Heute werden DALI-Szenen 1:1 durchgereicht:
- Die Werte stehen im Treiber. In der ETS sind sie je Einzel-EVG als Parameter hinterlegt (ohne Speicher im Gateway) und werden über die Schaltflächen *Schreiben*/*Lesen* übertragen. Nach einem Treibertausch müssen sie neu geschrieben werden. Gruppen haben keine eigenen Szenenwerte.
- Das Szenenobjekt am Einzel-EVG bzw. an der Gruppe ruft KNX-Szene n als DALI-Szene n−1 auf. Für das zentrale Szenenobjekt steht die Zuordnung KNX-Szene → DALI-Szene → Adresse/Gruppe/Broadcast in einer getrennten Tabelle.
- Die Farbe geht nur als RGB, ohne Weiß.
- Vor allem: **Nach einer Szene ist das Gateway „blind“.** Es kennt die angefahrenen Werte nicht; *Schalten*, *Dimmen* und *Farbe Status* bleiben bei Einzel-EVGs, Gruppen und Broadcast auf dem alten Wert, und *Ein*, Sperre und HCL arbeiten mit veralteten Werten weiter. Damit verlieren die Statusobjekte nach der ersten Szene ihren Sinn.

**Vorschlag:** Szenen wie bei KNX-Aktoren pro Kanal und Gruppe als Parameter (Ein/Aus, Helligkeit, Farbe inklusive Weiß), ausgeführt über die normale Ansteuerung, also mit Status und bei RGBW über das Sammelfenster; Lernen per KNX speichert den aktuellen Zustand im Gateway. DALI-Szenen könnten als Option für den gleichzeitigen Abruf vieler Treiber bleiben (ein Telegramm, synchron, auch von anderen DALI-Geräten abrufbar), dann mit Statusabfrage danach. Betrifft alle Kanaltypen, deshalb nicht Teil des RGBW-PR (22./23.11.).

### Hinweis: Farbtelegramm bei ausgeschaltetem Kanal (andere Farbtypen)

Bei HSV, RGB, TW und xyY schickt ein Farbtelegramm an einen ausgeschalteten Kanal die Farbe an den Treiber und setzt die Statusobjekte auf *Ein* mit dem Tag-Einschaltwert (`// TODO get real` in `koHandleColor`), obwohl die Lampe aus bleibt. RGBW lässt den Status auf *Aus*. Die anderen Farbtypen haben wir bewusst nicht geändert. **Vorschlag:** HSV, RGB, TW und xyY ebenso anpassen, damit sich alle Farbtypen gleich verhalten und der Status überall den tatsächlichen Zustand der Lampe zeigt.

## 7. Mögliche Verbesserungen an der RGBW-Erweiterung

Diese Punkte betreffen nicht den Ausgangscode, sondern unsere RGBW-Erweiterung selbst. Sie sind nicht Teil des RGBW-PR.

### Broadcast-Objekt *Farbe RGBW* nur bei Bedarf einblenden

- **Heute:** Das Objekt *Broadcast Farbe RGBW* ist in der ETS bei jedem Gerät sichtbar, auch wenn kein Kanal und keine Gruppe auf RGBW steht. Ohne RGBW hat es keine Funktion. (*Broadcast Zurück* ist nach dem Review entfernt.)
- **Vorschlag:** neuer Parameter auf *Dali-GW → Allgemein*, z. B. „RGBW-Broadcast-Objekt anzeigen“ (Nein/Ja, ab Werk Nein), der nur in der ETS existiert und keinen Speicher im Gerät belegt (wie „Einschaltwert Tag über KO setzen“). Firmware und Speicherlayout bleiben unverändert.
- **Nicht möglich:** automatisch einblenden, sobald ein Kanal oder eine Gruppe auf RGBW steht. Die ETS kann ein Objekt nur von **einem** Parameter abhängig machen, nicht von 64 Kanälen und 16 Gruppen; das ginge höchstens über das ETS-Script.
- **Zu beachten:** Bei bestehenden Projekten mit verknüpftem Objekt würde die ETS es nach dem Update ausblenden (ab Werk *Nein*); die Verknüpfung müsste nach *Ja* neu gesetzt werden.
- **Stand:** vorbereitet und wieder zurückgenommen (27.11.), soll mit einem späteren PR kommen.

### Zentrales Szenenobjekt verwirft die Sammelfenster aller RGBW-Kanäle

- **Heute:** `DaliModule::koHandleScene` ruft `rgbwCancelAll()` für jeden passenden Eintrag der Szenentabelle auf. Dabei werden offene Sammelfenster und Helligkeitsziele **aller** RGBW-Einzel-EVGs und -Gruppen verworfen, nicht nur der von der Szene betroffenen. Der Aufruf steht außerdem vor der Prüfung *Speichern erlauben*; auch ein Lernbefehl, der übersprungen wird, verwirft die Fenster.
- **Folge:** Gerät ein Szenenabruf genau in die 80 ms, in denen an einem anderen RGBW-Kanal ein Fenster offen ist, geht dort der gesammelte Befehl verloren (die Lampe bleibt auf dem alten Wert). In der Praxis selten.
- **Vorschlag:** nur die betroffenen Kanäle und Gruppen abbrechen (Einzeladresse: dieser Kanal; DALI-Gruppe: diese Gruppe und die Einzel-EVGs darin, soweit das Gateway die Zuordnung kennt; Broadcast: alle) und den Abbruch erst nach der Prüfung *Speichern erlauben* ausführen. Beim Lernen (`STORE DTR AS SCENE`) ist kein Abbruch nötig, weil sich der Pegel nicht ändert.
- **Stand:** offen (gefunden 29.11., unverändert im PR-Stand `rgbw-v2`), späterer PR.
