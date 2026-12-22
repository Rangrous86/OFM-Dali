# OFM-Dali – RGBW-Erweiterung

*[English version](README.en.md)*

Dieser Fork erweitert das OpenKNX-DALI-Gateway (`OFM-Dali`, Gerät `GW-REG1-Dali`) um **RGBW**: Rot, Grün, Blau und Weiß über **ein 6-Byte-Objekt nach KNX DPT 251.600** (`DPT_Colour_RGBW`), wie es z. B. das MDT DALI-Control-Gateway anbietet. Angesteuert werden DALI-DT8-Treiber mit **einer** Kurzadresse je Leuchte (RGBW-Modus).

| | |
|---|---|
| **Stand** | `rgbw-v2`: PR-Stand nach dem Review vom 22.12.2026, Commit `6ee8b33`, Branch `rgbw-v2` dieses Forks |
| **Basis** | `OpenKNX/OFM-Dali`, Branch `v1dev`, Commit `493201d` |
| **ETS-Applikation** | Die Versionsnummer legt das Geräteprojekt `GW-REG1-Dali` fest; sie ist nicht Teil dieses PR. Getestet mit einer lokal erzeugten 0.14 (`ReplacesVersions` bis 0.13). Das offizielle Release ist 0.12; ein Gerät mit 0.12 lässt sich direkt aktualisieren. |
| **Getestet** | 20.–22.12.2026 am RP2040-Gateway (`GW-REG1-Dali`, Tests RP1–RP10) und am ESP32-Gateway (REG1-LAN-TP-Dali, Tests ES1–ES7) mit fünf DA4-M als RGBW, RGB, Tc und DT6: Einzel-EVG, Gruppen (auch gemischt), Sperre, relatives Dimmen, Gruppenfarbe an die Mitglieder, *Broadcast RGBW*, Helligkeit aus dem RGBW-Wert, HCL (an TW). Alle bestanden, einzelne nach Korrekturen ([Testprotokoll, Abschnitt 9](doc/RGBW-Testprotokoll.md#9-überarbeitung-nach-dem-review-rgbw-v2-und-hardwaretest-rp2040esp32)). Die Tests zum ersten PR-Stand vom November stehen in den Abschnitten 1–8 des Testprotokolls. |
| **Unverändert** | die Farbtypen HSV, RGB, TW und xyY sowie alle anderen Kanaltypen, bis auf die in Abschnitt 3 genannten Änderungen |

## Inhalt

1. [Was ist das?](#1-was-ist-das)
2. [Was ist neu?](#2-was-ist-neu)
3. [Was ist geändert?](#3-was-ist-geändert)
4. [Einrichtung von RGBW in der ETS](#4-einrichtung-von-rgbw-in-der-ets)
5. [Verhalten im Betrieb](#5-verhalten-im-betrieb)
6. [Einschränkungen und Hinweise](#6-einschränkungen-und-hinweise)
7. [Installation](#7-installation)
8. [Test](#8-test)
9. [Konsole](#9-konsole)
10. [Offen](#10-offen)
11. [Weitere Dokumente](#11-weitere-dokumente)
12. [Begriffe und Kürzel](#12-begriffe-und-kürzel)

## 1. Was ist das?

Das Gateway kann bisher Farbe als HSV, RGB, Farbtemperatur (TW) und xyY ansteuern, aber keinen eigenen Weißkanal. Viele RGBW-Leuchten und Visualisierungen (z. B. Home Assistant) arbeiten mit vier Kanälen. Die Erweiterung ergänzt dafür den Farbtyp **RGBW**:

- **Ein Objekt** *Farbe RGBW* mit R, G, B, W und Gültigkeitsbits je Kanal (DPT 251.600), dazu ein Statusobjekt.
- **DALI DT8, ein Treiber, eine Kurzadresse:** RGB-Pegel und Weiß-Pegel gehen als temporäre Farbe an den Treiber (`SET TEMPORARY RGB DIMLEVEL`, `SET TEMPORARY WAF DIMLEVEL`). Das DT6-Prinzip „vier Adressen für vier Kanäle“ wird nicht unterstützt.
- **Farbe und Helligkeit in einem Fade:** Der Treiber hat nur eine Fade-Engine; jeder neue Befehl bricht einen laufenden Fade ab. Deshalb gehen Farbe und Helligkeit, wo es nötig ist, als **ein** Befehl raus (temporäre Farbe + `DAPC`, automatische Aktivierung nach IEC 62386-209).

Telegramm DPT 251.600:

| Byte | Inhalt |
|---|---|
| 0 | Rot (0–255, in der ETS 0–100 %) |
| 1 | Grün |
| 2 | Blau |
| 3 | Weiß |
| 4 | reserviert (0x00) |
| 5 | Bit 3 = R gültig, Bit 2 = G gültig, Bit 1 = B gültig, Bit 0 = W gültig |

Beispiele: rein Weiß `00 00 00 FF 00 0F`, nur Rot ändern `FF 00 00 00 00 08` (bei Einzeladressen; die anderen Kanäle bleiben), alles aus `00 00 00 00 00 0F`.

Ob Werte unter 100 % die Helligkeit ändern, hängt vom Parameter *Helligkeit bei RGBW* ab (Abschnitt 4):
- **Über Objekt „Dimmen absolut“** (Standard): Die Werte bestimmen nur die **Mischung**. `00 00 00 80 00 0F` ist wie `00 00 00 FF 00 0F` reines Weiß. Die Helligkeit kommt über *Dimmen absolut*, *Schalten* oder *Dimmen relativ*.
- **Aus dem RGBW-Wert:** Der größte Kanal ist die **Helligkeit**. `00 00 00 80 00 0F` ist dann Weiß mit etwa 50 %.

## 2. Was ist neu?

| Funktion | Kurz |
|---|---|
| **Farbtyp RGBW** für Einzeladressen und Gruppen | Objekte *Farbe RGBW* und *Farbe RGBW Status* (6 Byte). Nur gültig markierte Kanäle werden geändert (bei Einzeladressen); alle Kanäle 0 schaltet aus. |
| **Helligkeit bei RGBW** (Parameter) | *Über Objekt „Dimmen absolut“* (Standard: Farbe = nur Mischung) oder *Aus dem RGBW-Wert* (größter Kanal = Helligkeit, für Clients mit nur einem Objekt). |
| **Ein Befehl für Farbe und Helligkeit** | Telegramme innerhalb von 80 ms (Sammelfenster) gehen gemeinsam raus. Home Assistant schickt Farbe und Helligkeit etwa 20 ms auseinander; die Leuchte fadet in einem Zug. |
| **Gruppen geben den ganzen Zustand vor** | Jeder Gruppenbefehl bei brennender Gruppe trägt Farbe **und** Pegel; einzeln umgestellte Mitglieder kehren zum Gruppenzustand zurück. |
| **Gruppenfarbe an die Mitglieder** (alle Farbtypen) | Nach einem Farbbefehl an eine Gruppe übernehmen die Mitglieder mit **demselben** Farbtyp die Farbe und melden sie in ihrem Farbstatus (RGBW, RGB/HSV mit Einzelstatus, TW auch aus HCL). Bei RGBW gilt das auch, wenn die Gruppe ihre Farbe mit *Ein*, *Dimmen absolut* oder *Dimmen relativ* mitschickt. Es wird nicht umgerechnet. Mitglieder mit anderem Farbtyp meldet das Gateway beim Start im Log; in der ETS erklärt eine Kontexthilfe am Farbtyp der Gruppe das Verhalten. |
| **Farbe nach relativem Dimmen** | `UP`/`DOWN` brechen einen laufenden Farbwechsel ab. Nach dem relativen Dimmen sendet das Gateway deshalb die gespeicherte Farbe noch einmal (`ACTIVATE`); ein Farbwechsel direkt vor dem Dimmen erscheint nach dem Loslassen. Es sendet sie nicht, wenn der Treiber seine Farbe zuletzt aus einer Szene oder *Broadcast RGBW* bekommen hat; folgt sofort ein neuer Befehl, geht die Farbe mit ihm mit bzw. entfällt bei *Aus*. Ergänzung zum relativen Dimmen aus `v1dev`, mit der Lösung aus dem ersten PR-Stand (B25). |
| **Sperre bei RGBW** | Gemeinsame Sperre wie bei allen Kanaltypen: Sie wirkt auf die Helligkeit, die Farbe bleibt im Treiber. Eine Farbe, die kurz vor dem Sperrbefehl noch im Sammelfenster liegt, wird noch ausgeführt; mit einem Sperrwert zusammen in einem Fade. |
| **Broadcast – Farbe RGBW** (neues Modul-Objekt) | Farbe und Pegel an alle Leuchten in einem Befehl, ohne Status und ohne den gespeicherten Zustand zu ändern, z. B. für Alarm- oder Blinklicht. |
| **HCL bei RGBW** | HCL-Helligkeit beim Einschalten und bei brennender Lampe über das Sammelfenster (ein Fade mit der Farbe, Status nachgeführt); die HCL-Farbtemperatur wird bei RGBW übersprungen. Rangfolge der Werte in Abschnitt 5. Getestet im ersten PR-Stand (H1–H5); im Stand `rgbw-v2` getestet: HCL an einer TW-Gruppe mit Weitergabe an das Mitglied (RP10, ES5). |
| **Konsolenbefehle** | `getCol`, `aastat`, `aaon`, `aawin` (Abschnitt 9). |

## 3. Was ist geändert?

**Für alle Kanaltypen** (kleine Korrekturen und Ergänzungen am Ausgangscode, alle in der PR-Beschreibung genannt; Einzelheiten in der [Gegenüberstellung](doc/RGBW-Gegenueberstellung.md), Abschnitt 7):

- Die Startwerte für „Einschalten mit letztem Wert“ sind DALI-Pegel für 100 % bzw. 10 % (vorher die Zahlen 100 und 10, also ≈ 1,5 % bzw. 0,1 %).
- *Rot/Grün/Blau absolut* setzt jetzt *RGB Farbe Status* und den jeweiligen Einzelstatus, wie *RGB Farbe*. Vorher blieben die Status-Objekte unverändert, eine Visualisierung zeigte die alte Farbe.
- Kommt direkt nach dem relativen Dimmen ein neuer Befehl (*Ein*, *Aus*, *Dimmen absolut*, Sperre, Gruppe, *Broadcast Schalten*), wird die ausstehende Pegelabfrage verworfen. Vorher antwortete der Treiber mitten aus dem neuen Fade, und der Status blieb z. B. auf „Ein, 15 %“, obwohl die Lampe aus war (Befund G35).
- Gruppenfarbe an die Mitglieder mit gleichem Farbtyp (Abschnitt 2), mit Warnung im Log und Kontexthilfe in der ETS.
- ETS: Tippfehler „Einschalten bei rlativ“ in der Gruppe behoben. Nur Darstellung: Einzel-EVG und Gruppe zeigen die Blöcke gleich, in der Reihenfolge *Farbe*, *Treppenlicht*, *Sperre*; beim Einzel-EVG heißt es wie bei der Gruppe *Verhalten bei Sperre* (vorher *Sperren*).

**Nur bei RGBW** (der bisherige Weg bleibt für alle anderen Typen):

- Schalten, Dimmen und Farbe laufen über das Sammelfenster; Ausschalten ist sofort ein `DAPC 0`.
- *Schalten Status* kommt bei *Heller* aus „aus“ sofort (sonst erst mit dem nächsten Dimmstatus, Befund G16).
- Nach dem relativen Dimmen wird die gespeicherte Farbe unmittelbar vor der Abfrage des Endpegels erneut gesendet (Abschnitt 2).
- Sperre: die gemeinsame Sperre; ein offenes Sammelfenster wird vorher ausgeführt (Abschnitt 2).
- Szene, Broadcast und Gruppenbefehl verwerfen ein offenes Sammelfenster (der Treiber ist dann schon gestellt).
- Broadcast *Schalten* sendet nur den Pegel, keine Farbe.
- HCL: Die Farbtemperatur wird übersprungen (sonst ginge ein DT8-Farbtemperaturbefehl an den RGBW-Treiber); die HCL-Helligkeit bei brennender Lampe läuft über das Sammelfenster.
- Treppenlicht: RGBW ist mit Treppenlicht nicht zulässig. Die ETS zeigt einen Fehler, und die Firmware behandelt einen solchen Kanal nicht als RGBW.

**ETS und Speicher:** Der Parameter *Farbe ansteuern per* hat jetzt 3 Bit, weil RGBW der fünfte Wert ist. Er liegt deshalb an anderer Stelle im Parameterspeicher (Einzeladresse Byte 21, Gruppe Byte 17). Der neue Parameter *Helligkeit bei RGBW* liegt beim Einzel-EVG in einem der frei gewordenen Bits (Byte 7), bei der Gruppe in einem bisher freien Bit (Byte 17). Belegung im Detail: [Gegenüberstellung](doc/RGBW-Gegenueberstellung.md), Abschnitt 6. Die Blockgröße ist unverändert. KNX-Speicher: 63 Byte frei. Neu in der ETS sind außerdem das Broadcast-Objekt *Farbe RGBW*, die Fehlermeldung bei RGBW mit Treppenlicht und die Kontexthilfe *Farbtyp in Gruppen*. Die vollständige Liste aller ersetzten Stellen im Ausgangscode, einschließlich der Änderungen ohne sichtbare Wirkung (z. B. `currentColor` wird mit 0 initialisiert), steht in der [Gegenüberstellung](doc/RGBW-Gegenueberstellung.md), Abschnitt 2.

## 4. Einrichtung von RGBW in der ETS

Voraussetzung: Eine ETS-Applikation mit RGBW ist importiert und das Gerät eingefügt bzw. aktualisiert (Abschnitt 7). Getestet mit einer lokal erzeugten 0.14.

### 4.1 Treiber adressieren und Gruppen zuordnen

1. *Dali-GW → Adressierung*: Treiber scannen und Kurzadresse vergeben. Kurzadresse n gehört zum Kanal An.
2. Beim Kanal den Reiter *DALI Einstellungen* öffnen.
   - Unter *Gruppen* die DALI-Gruppen anhaken (z. B. A0 in Gruppe 0 und 1).
   - **Empfehlung für RGBW:** *Power On Level* und *Failure On Level* auf **„Inaktiv“** setzen. Dann kommt der Treiber nach einem Ausfall seiner Versorgung mit dem letzten Pegel und der letzten Farbe zurück (mit dem Werkswert 100 %: voll weiß) und bleibt bei einem Ausfall des DALI-Busses unverändert.
   - *Fade Time* nach Wunsch einstellen (im Test 1 s).
3. *Auf Gerät übertragen*. Die Werte stehen danach im Treiber. Bitte nur einstellen, wenn nötig, und nicht laufend ändern: Der Speicher des Treibers verträgt nur begrenzt viele Schreibvorgänge.

### 4.2 Einzeladresse (Kanal An)

*Dali-GW → Einzeladresse → An*

| Parameter | Einstellung bei RGBW |
|---|---|
| *Gerätetyp* | **DT8 – Farbe** (mit *Typ auslesen* prüfbar) |
| *Farbe ansteuern per* | **RGBW** |
| *Helligkeit bei RGBW* | **Über Objekt „Dimmen absolut“** (Standard): Die Farbe ist nur die Mischung, die Helligkeit kommt über *Dimmen absolut*, *Schalten* und *Dimmen relativ*. Richtig für Visualisierungen mit eigener Helligkeitsadresse (z. B. Home Assistant mit `brightness_address`).<br>**Aus dem RGBW-Wert:** Der größte Kanal ist die Helligkeit. Für Clients, die nur ein Farbobjekt haben. |
| *Einschaltwert Tag / Nacht* | Helligkeit beim Einschalten, wenn keine HCL-Helligkeit aktiv ist; **0 = letzter Dimmwert**. Wer beim Einschalten den letzten Dimmwert will, muss hier 0 einstellen, sonst gilt der eingestellte Wert (Rangfolge in Abschnitt 5) |
| *Sperrobjekt anzeigen* | optional; dann *Sperren bei*, *Verhalten bei Sperre* (Keine Änderung / Anschalten = Einschaltwert / Ausschalten / Fester Wert in %) und *Verhalten bei Entsperren*. Bei RGBW wie bei allen Kanaltypen: Die Sperre stellt nur den Pegel, die Farbe bleibt im Treiber. *Anschalten* nimmt den Einschaltwert Tag/Nacht (0 = letzter Wert). Eine Farbe, die kurz vor dem Sperrbefehl noch im Sammelfenster liegt, wird noch ausgeführt, mit einem Sperrwert zusammen in einem Fade. |
| *HCL aktivieren* | Helligkeit möglich, hat beim Einschalten Vorrang vor Tag/Nacht; eine aktivierte Farbtemperatur wird bei RGBW übersprungen. HCL-Helligkeit mit RGBW getestet im ersten PR-Stand (H1–H5); HCL beachtet die Sperre nicht (Befund G24, alle Kanaltypen). |
| *Betriebsart* | **nicht** Treppenlicht: RGBW mit Treppenlicht ist nicht zulässig, die ETS zeigt dann einen Fehler. |
| *Farbe übertragen per* | ohne Bedeutung bei RGBW (ausgeblendet) |

Objekte, am Beispiel A0 (je Kanal 20 Nummern weiter, A1 = 320–327):

| Nr. | Objekt | DPT | Richtung |
|---|---|---|---|
| 300 | Schalten | 1.001 | Eingang |
| 301 | Schalten Status | 1.001 | Ausgang |
| 302 | Dimmen relativ | 3.007 | Eingang |
| 303 | Dimmen absolut | 5.001 | Eingang |
| 304 | Dimmen Status | 5.001 | Ausgang |
| 305 | Sperren (falls eingeblendet) | 1.001 | Eingang |
| 306 | **Farbe RGBW** | **251.600**, 6 Byte | Eingang |
| 307 | **Farbe RGBW Status** | **251.600**, 6 Byte | Ausgang |

### 4.3 Gruppe (Gn)

*Dali-GW → Gruppen → Gn*

- *Gerätetyp* **Farbig**, *Farbe ansteuern per* **RGBW**. Die übrigen Parameter sind dieselben wie bei der Einzeladresse (4.2), einschließlich *Helligkeit bei RGBW*; Treppenlicht ist auch hier mit RGBW nicht zulässig.
- Welche Treiber zur Gruppe gehören, legt der Reiter *DALI Einstellungen* der Treiber fest (4.1), nicht die Gruppe.
- Objekte wie bei der Einzeladresse, z. B. G0 = 1800–1807, G1 = 1819–1826, G2 = 1838–1845.
- Eine Gruppe bekommt immer die vollständige Farbe: Kanäle ohne Gültigkeitsbit werden 0 (Abschnitt 6).
- Mitglieder mit **demselben** Farbtyp übernehmen die Gruppenfarbe in ihren Farbstatus (Abschnitt 2). Ein Mitglied mit anderem Farbtyp, z. B. ein RGB-Treiber in einer RGBW-Gruppe, folgt Schalten und Pegel der Gruppe, sein Farbstatus aber nicht. Das Gateway meldet das beim Start im Log, die ETS erklärt es in der Kontexthilfe am Farbtyp der Gruppe.

### 4.4 Broadcast (Modul)

*Dali-GW → Allgemein*

| Nr. | Objekt | DPT |
|---|---|---|
| 21 | Dali: Broadcast – Schalten | 1.001 |
| 22 | Dali: Broadcast – Dimmen absolut | 5.001 |
| 26 | **Dali: Broadcast – Farbe RGBW** | 251.600, 6 Byte |

### 4.5 Beispiel Home Assistant (optional)

KNX-Licht mit eigener Helligkeitsadresse, passend zu *Helligkeit bei RGBW* = *Über Objekt „Dimmen absolut“*:

```yaml
knx:
  light:
    - name: "DALI RGBW A0"
      address: "20/0/0"
      state_address: "20/0/4"
      brightness_address: "20/0/1"
      brightness_state_address: "20/0/5"
      rgbw_address: "20/0/2"
      rgbw_state_address: "20/0/3"
```

Ohne `brightness_address` schickt Home Assistant nur das Farbobjekt; dafür *Helligkeit bei RGBW* = *Aus dem RGBW-Wert* einstellen.

## 5. Verhalten im Betrieb

| Telegramm | Am Treiber | Status |
|---|---|---|
| *Schalten* Ein / *Dimmen absolut* > 0 | gespeicherte Farbe + Pegel in **einem** Fade (*Ein*: Einschaltwert nach der Rangfolge unten) | Schalten Ein, Dimmen % |
| *Schalten* Aus / *Dimmen absolut* 0 / Farbe alle 0 | `DAPC 0`, die Farbe bleibt im Treiber und im Gateway gespeichert | Aus, 0 % |
| Farbe an einen ausgeschalteten Kanal | Farbe wird im Treiber gesetzt, die Lampe **bleibt aus**; kommt im Fenster auch *Ein* oder eine Helligkeit, ein gemeinsamer Befehl | nur *Farbe RGBW Status* |
| Farbe allein, Lampe an | Einzel-EVG: Farbe, der Pegel bleibt. Gruppe: Farbe + Gruppenpegel | Farbe |
| Helligkeit allein, Lampe an | Einzel-EVG: Pegel, die Farbe bleibt. Gruppe: Gruppenfarbe + Pegel | Dimmen % |
| Farbe + Helligkeit innerhalb von 80 ms | ein Befehl, ein Fade | beide |
| Farbe an eine Gruppe | wie oben; die Mitglieder mit demselben Farbtyp übernehmen die Farbe | Farbstatus der Gruppe und dieser Mitglieder |
| *Dimmen relativ* | wie in `v1dev` (`UP`/`DOWN`, Pegelabfrage je Schritt und am Ende; *Heller* aus „aus“ startet beim Minimum, *Dunkler* bis zum Minimum schaltet aus). Ein offenes Sammelfenster geht vorher raus; vor der Abfrage am Ende die gespeicherte Farbe noch einmal mit `ACTIVATE` (B25), außer nach Szene oder *Broadcast RGBW*. Ein neuer Befehl direkt danach ersetzt Abfrage und Nachsenden | Schalten Ein sofort, Dimmen % am Ende |
| Szene | unverändert: der Treiber fährt seine gespeicherte Szene an; ein offenes Sammelfenster wird verworfen | nicht nachgeführt |
| HCL (aktiv, Modus Auto) | *Ein*: HCL-Pegel mit der gespeicherten Farbe in einem Fade. Nachführung bei brennender Lampe (*HCL anwenden* = „Auch wenn eingeschaltet ist“) wie *Dimmen absolut*. Farbtemperatur übersprungen. HCL beachtet die Sperre nicht (Befund G24, alle Kanaltypen) | Dimmen %, wie *Dimmen absolut* |
| Treppenhauslicht | mit RGBW nicht zulässig (Fehler in der ETS); ein solcher Kanal läuft wie im Ausgangscode ohne RGBW-Behandlung | wie im Ausgangscode |
| Sperren | gemeinsame Sperre wie bei allen Kanaltypen, nur Pegel: *Anschalten* = Einschaltwert Tag/Nacht (0 = letzter Wert), *Ausschalten* = aus, *Fester Wert* in Prozent; Gruppen nutzen ihre eigenen Parameter. Ein offenes Sammelfenster wird vorher ausgeführt, eine Farbe daraus geht mit dem Sperrpegel in einem Fade | folgt |
| Während der Sperre | *Schalten*, *Dimmen*, *Farbe* werden verworfen (`is locked`) | – |
| Entsperren | *Verhalten bei Entsperren* | folgt |
| Broadcast *Schalten* | nur Pegel an alle (100 % bzw. aus), jede RGBW-Leuchte in der Farbe aus ihrem Treiber; offene Sammelfenster werden verworfen | Schalten aller Kanäle und Gruppen |
| *Broadcast – Farbe RGBW* | Farbe an alle RGBW-Treiber, Pegel (größter Kanal) an **alle** Treiber; alle 0 = aus | kein Status |

**Welcher Pegel gilt?**
1. **Zugeschickter Pegel:** *Dimmen absolut*, *Dimmen relativ*, nach einem Neustart der aus dem Treiber gelesene Pegel, im Modus Auto auch die HCL-Nachführung. Er ist der letzte Pegel; eine Gruppenfarbe bei brennender Gruppe geht mit ihm raus. Ein von Hand gesendeter Pegel schaltet die HCL nur auf *Manu*, wenn *Helligkeit geändert wird* angehakt ist (ab Werk **nicht**); eine Farbe schaltet ab Werk auf *Manu* (*Farbe/Temperatur geändert wird*). Nach dem nächsten *Aus* läuft die HCL wieder automatisch.
2. **HCL-Helligkeit**, wenn HCL aktiv ist und im Modus Auto steht: gilt beim Einschalten (*Ein*) und, wenn kein letzter Pegel bekannt ist, für eine Gruppenfarbe bei brennender Gruppe.
3. **Einschaltwert Tag/Nacht**, wenn keine HCL-Helligkeit aktiv ist. Steht er auf **0**, kommt der letzte Dimmwert.

*Ein* nimmt also immer den Einschaltwert (HCL, sonst Tag/Nacht), wie bei allen anderen Kanaltypen. Den letzten Dimmwert beim Einschalten gibt es nur mit Einschaltwert 0. *Anschalten* beim Sperren und Entsperren nimmt wie bei allen Kanaltypen nur den Einschaltwert Tag/Nacht, ohne HCL. *Min/Max* sind Grenzen und gelten für alle Werte.

**Blinklicht:** z. B. *Broadcast – Farbe RGBW* im Wechsel Rot 100 % und „alles 0“. Eine Rückkehr in den Zustand von vorher gibt es nicht mehr (*Broadcast – Zurück* ist nach dem Review entfernt); danach jede Gruppe bzw. Leuchte neu schalten oder eine Szene aufrufen. Vorschlag für alle Kanaltypen: Befund F1.

## 6. Einschränkungen und Hinweise

- **Überlappende Gruppen:** Liegt ein Treiber in mehreren Gruppen, gilt der zuletzt gesendete Befehl. Die Einzelkanäle folgen Schalten und Pegel der Gruppe (`v1dev`) und, bei gleichem Farbtyp, auch ihrer Farbe; die Statusobjekte der **anderen** Gruppen werden nicht nachgeführt. Wer mehrere Gruppen auf denselben Zustand bringen will, sendet an jede Gruppe den passenden Befehl.
- **Gruppen bekommen immer die vollständige Farbe:** Kanäle ohne Gültigkeitsbit werden bei Gruppen 0.
- **Einzel-EVG:** Zwei getrennte Befehle (mehr als 80 ms auseinander) können sich den Fade gegenseitig abbrechen. Farbe und Helligkeit gemeinsam ändern = beides innerhalb von 80 ms senden.
- **Farbe direkt vor relativem Dimmen:** Kommt *Dimmen relativ* kurz nach einer Farbe (z. B. Taster gleich nach dem Farbwechsel), dimmt die Lampe zuerst in der alten Farbe und blendet nach dem Loslassen in die neue (B25).
- **Einschalten mit neuer Farbe aus „aus“:** Die Farbe blendet von der im Treiber gespeicherten Farbe über; bei niedrigem Pegel ist kurz eine Mischfarbe zu sehen (normgerecht). Ohne Mischfarbe: neue Farbe zuerst bei ausgeschalteter Lampe senden, dann einschalten.
- **Nach einem Neustart des Gateways** ist die Farbe bis zum ersten Farbtelegramm unbekannt (Ein/Aus und Pegel werden aus dem Treiber gelesen). Bis dahin geht beim Einschalten nur der Pegel.
- **Broadcast bei gemischten Anlagen:** Der Pegel von *Broadcast – Farbe RGBW* wirkt auch auf normale Dimm- und Schalttreiber; ihr Status wird dabei nicht nachgeführt (Vorschlag F3 in den [Befunden](doc/RGBW-Befunde-Ausgangscode.md)).
- **Szenen:** unverändert gegenüber dem Ausgangscode, der Treiber fährt Pegel und Farbe selbst an; mit RGBW nicht getestet. Szenenfarbe per Konfigurationstransfer ohne Weiß; Szenen im Treiber mit Pegel **und** Farbe speichern. Ein offenes Sammelfenster wird beim Szenenaufruf verworfen.
- **HCL:** mit `v15` angepasst (Farbtemperatur bei RGBW übersprungen, Helligkeit über das Sammelfenster, Vorrang vor Tag/Nacht) und im ersten PR-Stand getestet (H1–H5); im Stand `rgbw-v2` nur an einer TW-Gruppe getestet (RP10, ES5). HCL beachtet die Sperre nicht (G24, alle Kanaltypen); die frühere RGBW-Korrektur (H6) ist mit dem eigenen Sperrzweig entfallen. Nicht getestet: Kurve „Zeittabelle“. Die HCL-Farbtemperatur hat bei RGBW keine Wirkung. Die HCL braucht eine gültige Uhrzeit und den Standort, sonst meldet das Log jede Minute `Ungueltige Sonnenstandsdaten`. Ausgangscode, alle Kanaltypen: Nach *Manu* → *Auto* gilt beim ersten *Ein* bis zur nächsten vollen Minute noch der HCL-Wert vom Wechsel auf *Manu* (G23 in den [Befunden](doc/RGBW-Befunde-Ausgangscode.md)).
- **Treppenhauslicht:** RGBW ist mit Treppenlicht nicht zulässig, die ETS zeigt einen Fehler. Ein solcher Kanal läuft wie im Ausgangscode ohne RGBW-Behandlung. Treppenlicht mit RGBW kann bei Bedarf später kommen (Abschnitt 10, Ideen).
- **Treiber:** getestet nur mit dem DA4-M (RGBW-Modus), an zwei Gateways (RP2040 und ESP32). Der Treiber muss die automatische Aktivierung können (DT8, ab Werk an; prüfen mit `aastat`).
- **Func-Taste am Gerät** (*Alle Ein/Aus/Umschalten*: `RECALL MAX`/`OFF`) ohne RGBW-Behandlung, wie im Ausgangscode; Zustand und Status werden dabei nicht nachgeführt (G13 in den [Befunden](doc/RGBW-Befunde-Ausgangscode.md)).

## 7. Installation

**Voraussetzungen:** Windows mit Git, VS Code + PlatformIO, ETS, OpenKNXproducer ≥ 3.11.6. Hardware `GW-REG1-Dali` (RP2040) oder REG1-LAN-TP-Dali (ESP32), DALI-Netzteil, DT8-RGBW-Treiber (z. B. DA4-M, Schalter auf *RGBW*).

**1. Firmware-Projekt mit diesem Fork einrichten**

```powershell
git clone -b v1dev https://github.com/OpenKNX/GW-REG1-Dali.git
cd GW-REG1-Dali
git config --global url."https://github.com/".insteadOf "git@github.com:"
restore/Restore-Dependencies.ps1

cd ../OFM-Dali
git remote add rgbw https://github.com/Rangrous86/OFM-Dali.git
git fetch rgbw
git checkout -B rgbw-v2 rgbw/rgbw-v2
```

`lib/OFM-Dali` im Firmware-Projekt ist ein Link auf diesen Ordner. Updates: im Ordner `OFM-Dali` `git pull rgbw rgbw-v2`. (`v1dev` im Fork ist der erste PR-Stand vom November und bleibt unverändert.)

**2. Version setzen und ETS-Applikation erzeugen**

In `GW-REG1-Dali/src/DaliGateway.xml`:

```xml
ApplicationVersion="0.14.0"
ReplacesVersions="0.0 0.10 0.11 0.12 0.13"
```

In derselben Datei bei `OFM-Dali` die Prüfung `op:verify … ModuleVersion` auf die Version aus `OFM-Dali/library.json` setzen (derzeit `0.13`), sonst bricht der Producer ab.

```powershell
cd ..\GW-REG1-Dali
& "$HOME\bin\OpenKNXproducer.exe" create --Debug -h include/knxprod.h src/DaliGateway
```

Der Producer erzeugt `include/knxprod.h` und `src/DaliGateway.knxprod`. Der PlatformIO-Build erzeugt den Header nicht neu, deshalb nach jeder Änderung an den XML-Dateien zuerst den Producer laufen lassen.

**3. Build und Flashen**

```powershell
& "$HOME\.platformio\penv\Scripts\platformio.exe" run -e develop_REG1_USB_V1
```

Das Gateway in den Bootloader bringen (BOOTSEL-Taste oder Konsolenbefehl `bootloader`). Es meldet sich als Laufwerk `RPI-RP2`; `.pio/build/develop_REG1_USB_V1/firmware.uf2` dorthin kopieren. Laufwerk vorher prüfen:

```powershell
Get-Volume | Where-Object FileSystemLabel -eq 'RPI-RP2'
```

ESP32 (REG1-LAN-TP-Dali): Build und Upload über USB in einem Schritt (`COMx` = serieller Anschluss des Gateways):

```powershell
& "$HOME\.platformio\penv\Scripts\platformio.exe" run -e develop_REG1_LAN_TP_DALI -t upload --upload-port COMx
```

Der erste Build kann mit fehlendem `file_index_html.h` abbrechen; der zweite läuft durch (G31 in den [Befunden](doc/RGBW-Befunde-Ausgangscode.md)).

**4. ETS**

`DaliGateway.knxprod` importieren. Ein Gerät mit 0.12 oder 0.13 per *Aktualisieren* umstellen, sonst neu einfügen. Parametrieren (Abschnitt 4), Download. Bis zum Download blinken die LEDs, wenn die Konfiguration nicht zur Version passt.

**Prüfen:** Konsole (115200 Baud, aus dem Projektordner starten):

```powershell
& "$HOME\.platformio\penv\Scripts\platformio.exe" device monitor --environment develop_REG1_USB_V1
```

Beim ESP32: `device monitor --environment develop_REG1_LAN_TP_DALI --port COMx`.

`i` zeigt die Firmware-Version und *Configured*; `aastat` zeigt für jeden RGBW-Kanal *automatic activation ON*.

## 8. Test

### 8.1 Aufbau (Hardwaretest nach dem Review, 20.–22.12.2026)

| | |
|---|---|
| Gateways | `GW-REG1-Dali` (RP2040, USB) und REG1-LAN-TP-Dali (ESP32), nacheinander am selben DALI-Bus; beim ESP32 die Konfiguration aus der ETS unverändert übernommen |
| Treiber | fünf DA4-M: **A0** RGBW (G0), **A1** RGBW (G0 + G3), **A2** RGB (G1 + G3), **A3** Tc (G2, 1500–10000 K), **A4** DT6 (keine Gruppe); Fade-Zeit 1,0 s, Dimmkurve logarithmisch |
| Gruppen | **G0** RGBW (A0 + A1), **G1** RGB (A2), **G2** TW (A3), **G3** RGBW gemischt (A1 RGBW, A2 RGB) |
| ETS | Applikation 0.14 (lokal erzeugt), *Helligkeit bei RGBW* = über Objekt; Sperre an A0 und A4: Sperrwert 20 %, beim Entsperren keine Änderung; HCL Kurve 1 „Sonnenstand“ (Standort = Vorgabe des Gateways), G2 mit HCL Kurve 1, *HCL anwenden* = „Nur beim Einschalten“ |
| Senden | Home Assistant (`knx.send`; Telegramme mit festem Abstand über eine nicht gespeicherte Aktionsfolge) und ETS-Gruppenmonitor |
| Beobachten | Leuchten, ETS-Gruppenmonitor, Gateway-Log (Log-Level *Debug*; beim ESP32 auch die DALI-Telegramme) |

Gruppenadressen im Testaufbau:

| Objekt | A0 | A1 | A2 | A3 | A4 |
|---|---|---|---|---|---|
| Schalten | 20/0/0 | 20/0/8 | – | – | 20/0/38 |
| Schalten Status | 20/0/4 | 20/0/12 | 20/0/25 | 20/0/35 | 20/0/41 |
| Dimmen relativ | 20/0/6 | – | – | – | – |
| Dimmen absolut | 20/0/1 | 20/0/9 | – | – | 20/0/40 |
| Dimmen Status | 20/0/5 | 20/0/13 | 20/0/26 | 20/0/36 | 20/0/42 |
| Farbe (Wert) | 20/0/2 | 20/0/10 | – | – | – |
| Farbe Status | 20/0/3 | 20/0/11 | 20/0/27 (RGB), 20/0/28–30 (R/G/B) | 20/0/37 (Tc) | – |
| Sperren | 20/0/86 | – | – | – | 20/0/87 |

| Objekt | G0 (RGBW) | G1 (RGB) | G2 (TW) | G3 (RGBW gemischt) |
|---|---|---|---|---|
| Schalten / Status | 20/0/43 / 44 | 20/0/50 / 51 | 20/0/66 / 67 | 20/0/73 / 74 |
| Dimmen relativ | 20/0/45 | 20/0/52 | 20/0/68 | 20/0/75 |
| Dimmen absolut / Status | 20/0/46 / 47 | 20/0/53 / 54 | 20/0/69 / 70 | 20/0/76 / 77 |
| Farbe / Status | 20/0/48 / 49 | 20/0/55 / 56 (RGB) | 20/0/71 / 72 (Tc) | 20/0/78 / 79 |
| Rot / Grün / Blau (je relativ, absolut, Status) | – | 20/0/57–59 / 60–62 / 63–65 | – | – |

Broadcast: Schalten 20/0/81, Dimmen absolut 20/0/82, Farbe RGBW 20/0/83. Tag/Nacht 20/0/84, Szene 20/0/85, HCL Kurve 1 20/0/88 und 20/0/89 (zum Beobachten). Die HCL braucht eine gültige Uhrzeit: Ein Zeitgeber muss sie senden **und** Leseanfragen beantworten, denn das Gateway liest die Uhrzeit nach jedem Neustart. Ohne Uhrzeit meldet das Log jede Minute `Ungueltige Sonnenstandsdaten`.

### 8.2 Testablauf

Jeder Test: vorher beschreiben, was gesendet wird und was als bestanden gilt; dann senden. Ergebnisse, Logzeilen und die Korrekturen während des Tests stehen im [Testprotokoll, Abschnitt 9](doc/RGBW-Testprotokoll.md#9-überarbeitung-nach-dem-review-rgbw-v2-und-hardwaretest-rp2040esp32).

| # | Inhalt | Ergebnis |
|---|---|---|
| RP1 | Start: Warnung bei gemischter Gruppe | eine Warnung bei A2 **bestanden** |
| RP2 | RGBW-Grundfunktion A0: Ein, Rot, 30 %, Weiß, Aus | **bestanden** |
| RP3 | Relatives Dimmen A0 bis Aus und wieder hoch | **bestanden** |
| RP4 | ETS: Treppenlicht + RGBW, Kontexthilfe | **bestanden** |
| RP5, RP5b | Sperre A0 (RGBW) und A4 (DT6); Farbe direkt vor dem Sperren | **bestanden** (RP5b nach zwei Korrekturen) |
| RP6 | G0: Gruppenfarbe an die Mitglieder | **bestanden** |
| RP7 | G3 gemischt | **bestanden** |
| RP8 | G1 (RGB) mit *Rot absolut* | **bestanden** (nach Korrektur des Status) |
| RP9 | G2 (TW) | **bestanden** |
| RP10 | G2 mit HCL | **bestanden** |
| ES1–ES5 | Kurztest am ESP32 (wie RP2, RP5b, RP6, RP8, RP10) | **bestanden** |
| ES6a–e | Farbe direkt vor relativem Dimmen (Einzel-EVG und Gruppe, *Heller*/*Dunkler*, Gegentest) | **bestanden** (nach Wiederherstellung von B25; ES6a und ES6c mit dem Endstand wiederholt) |
| ES7a, ES7a2 | Mitglied einzeln umgefärbt, dann G0 *Dimmen absolut* bzw. *relativ* ohne Farbe: Farbstatus des Mitglieds | **bestanden** (nach Korrektur) |
| ES7b | *Aus* direkt nach dem relativen Dimmen: Lampe und Status | **bestanden** (nach zwei Korrekturen) |
| ES7c | *Broadcast RGBW*, danach relatives Dimmen: Farbe bleibt | **bestanden** (nach Korrektur) |
| ES7d | *Helligkeit aus dem RGBW-Wert* an G0: Rot 100 %, Blau 50 %, *Dimmen absolut* 25 % | **bestanden** |

Die Tests zum ersten PR-Stand (November 2026: Einzel-EVG, Gruppen, Broadcast, Sperre, Ausfall des Treibers, Neustart, Tag/Nacht, HCL) stehen in den Abschnitten 1–8 des Testprotokolls.

**Host-Test ohne Hardware:**

```bash
g++ -std=c++11 -Wall -Isrc test/test_rgbw_helper.cpp -o /tmp/test_rgbw && /tmp/test_rgbw
```

## 9. Konsole

| Befehl | Wirkung |
|---|---|
| `getCol yy [sel]` | fragt Farbtyp-Merkmale, Farbstatus und Farbwerte des Treibers `yy` ab, ändert nichts; ohne `sel`: Report (233–236), aktuell (9–12), temporär (201–204) je R, G, B, W |
| `aastat` | liest bei allen RGBW-Kanälen die DT8-Einstellung *automatische Aktivierung* |
| `aaon [yy]` | schaltet die automatische Aktivierung dauerhaft im Treiber ein (ohne `yy` bei allen RGBW-Kanälen); am DA4-M ab Werk an, deshalb dort ungetestet |
| `aawin nnn` | Sammelfenster in ms (0–1000, Standard 80, 0 = sofort senden); gilt bis zum Neustart |

**Funktioniert RGBW nicht wie beschrieben** (z. B. Farbe und Helligkeit kommen nicht in einem Fade): zuerst `aastat`, bei *OFF* `aaon`.

Wichtige Logzeilen: `Got RGBW: R G B W (valid X)`, `Send RGBW: R G B W` (mit dem Zusatz `(temporary, activated by the following DAPC)`, wenn ein `DAPC` folgt), `RGBW: level N with temporary color (one fade)`, `RGBW: level N`, `RGBW: group color with the group level N (one fade)`, `RGBW: color (ACTIVATE)`, `RGBW: color for a switched-off channel, lamp stays off (ACTIVATE)`, `RGBW: off`, `RGBW: all channels 0 -> switching off`, `RGBW: brightness from the color value: N %, level N`, `RGBW: color temperature skipped (N K)`, `Broadcast RGBW: …`. Beim Start, wenn ein EVG einen anderen Farbtyp als seine Gruppe hat: `Group N: color type of this EVG differs from the group, the group color is not tracked here` (Warnung). Nach dem relativen Dimmen steht vor der Endabfrage ein `Send RGBW` ohne Zusatz (B25), sofern die Farbe nachgesendet wird.

## 10. Offen

**Offen:**
- Regression der anderen Farbtypen und Kanaltypen auf Hardware: geprüft sind RGB, TW (Tc) und DT6 (RP2–RP10, ES1–ES7); HSV und xyY nur aus dem Code.
- HCL-Helligkeit an RGBW ist nur im ersten PR-Stand getestet (H1–H5), im Stand `rgbw-v2` nur HCL an TW.
- Szenen mit Farbe (KNX-Szenen und im Treiber gespeicherte Szenen) mit RGBW testen.
- Szenen insgesamt überarbeiten: Heute werden DALI-Szenen 1:1 durchgereicht; nach einer Szene kennt das Gateway die angefahrenen Werte nicht, alle Status bleiben auf dem alten Wert. Betrifft alle Kanaltypen, deshalb nicht Teil dieser Erweiterung (Vorschlag F4 in den [Befunden](doc/RGBW-Befunde-Ausgangscode.md)).
- Andere Treiber als der DA4-M. Ob andere RGBW-Treiber das Weiß ebenso über `SET TEMPORARY WAF DIMLEVEL` (236) erwarten, ist nicht geprüft (B8).
- Nachführen beim Entsperren und Sperre bei HCL (G24) für alle Kanaltypen: nach Absprache als eigener PR nach diesem.
- RGB + Farbtemperatur kombiniert (Issue #10): nach diesem PR.

**Ideen, bewusst zurückgestellt:**
- Treppenhauslicht mit RGBW. Heute in der ETS nicht zulässig; bei Bedarf in einer späteren Version.

**Für den Maintainer:** Abstimmung zur RGBW-Erweiterung in der [Gegenüberstellung](doc/RGBW-Gegenueberstellung.md), Abschnitt 7; Befunde und Vorschläge zum Ausgangscode und zur DALI-Bibliothek in [RGBW-Befunde-Ausgangscode.md](doc/RGBW-Befunde-Ausgangscode.md).

## 11. Weitere Dokumente

| Dokument | Inhalt |
|---|---|
| [doc/RGBW-Gegenueberstellung.md](doc/RGBW-Gegenueberstellung.md) | Änderungen am Code: ersetzte Stellen, Neues, Vorher/Nachher, Änderungen seit dem ersten PR-Stand, ETS und Speicher, vollständiges Diff |
| [doc/RGBW-Testprotokoll.md](doc/RGBW-Testprotokoll.md) | Versionsverlauf, Befunde zum Treiber (B1–B30), alle Testrunden mit Logs, Hardwaretest nach dem Review (Abschnitt 9) |
| [doc/RGBW-Befunde-Ausgangscode.md](doc/RGBW-Befunde-Ausgangscode.md) | Befunde im Ausgangscode und in der Bibliothek, für den Maintainer |
| [doc/Applikationsbeschreibung-Dali.md](doc/Applikationsbeschreibung-Dali.md) | Applikationsbeschreibung des Gateways, mit neuem Abschnitt RGBW |

## 12. Begriffe und Kürzel

**DALI und Treiber**

| Begriff | Bedeutung |
|---|---|
| EVG, Treiber | Elektronisches Vorschaltgerät am DALI-Bus; hier der LED-Treiber. *Einzel-EVG* = ein Treiber mit eigener Kurzadresse. |
| Kurzadresse A0–A63 | Einzeladresse eines Treibers am DALI-Bus (A0 = Kurzadresse 0). |
| Gruppe G0–G15 | DALI-Gruppe; ein Befehl an die Gruppe wird von allen Treibern der Gruppe gleichzeitig ausgeführt. |
| Broadcast | Befehl an alle Treiber am DALI-Bus. |
| DT8 | DALI-Gerätetyp 8: Treiber mit Farbsteuerung (Farbtemperatur, RGB, RGBW usw.). |
| DA4-M | Der getestete RGBW-Treiber (vier Kanäle, Modus RGBW). |
| Pegel | DALI-Helligkeitswert 0–254 (logarithmisch); 0 = aus, 254 = 100 %. |
| DAPC | *Direct Arc Power Control*: der direkte Befehl „Pegel N“. |
| Fade, Fade-Zeit | Weicher Übergang auf einen neuen Pegel bzw. eine neue Farbe; die Dauer stellt man im Treiber ein. Der DA4-M führt nur **einen** Fade gleichzeitig aus, ein neuer Befehl bricht einen laufenden ab. |
| Temporäre Farbe | Farbwerte, die der Treiber zunächst nur vormerkt (DT8-Befehle 235 für R/G/B und 236 für W) und erst mit `ACTIVATE` oder dem nächsten Pegelbefehl übernimmt. |
| `ACTIVATE` | DT8-Befehl: übernimmt die temporäre Farbe, ohne den Pegel zu ändern. |
| Automatische Aktivierung | DT8-Einstellung im Treiber: Der nächste Pegelbefehl übernimmt die temporäre Farbe mit, Farbe und Helligkeit blenden in **einem** Fade. Voraussetzung für RGBW in diesem Gateway (`aastat`, `aaon`). |
| MASK | Wert 255 = „kein Wert / unverändert“. |
| Power On Level, Failure On Level | Pegel, den der Treiber nach dem Einschalten seiner Versorgung bzw. bei einem Ausfall des DALI-Busses annimmt; „Inaktiv“ = MASK = letzter Zustand. |

**Gateway und RGBW-Erweiterung**

| Begriff | Bedeutung |
|---|---|
| Ausgangscode | Stand von `OpenKNX/OFM-Dali`, Branch `v1dev`, Commit `493201d`, auf dem dieser Stand aufbaut (der erste PR-Stand baute auf `a120578` auf). |
| DPT 251.600 | KNX-Datentyp „RGBW“: vier Werte (R, G, B, W) mit je einem Gültigkeitsbit, 6 Byte. |
| Gültigkeitsbits | Geben an, welche der vier Farbwerte im Telegramm gelten (Byte 5, Abschnitt 1). |
| Sammelfenster | Zeit (Standard 80 ms, `aawin`), die das Gateway nach einem Farb- oder Helligkeitstelegramm auf das zweite wartet, um beides als **einen** Befehl zu senden. |
| Helligkeit bei RGBW | Parameter: *Über Objekt „Dimmen absolut“* (Farbe = nur Mischung) oder *Aus dem RGBW-Wert* (größter Kanal = Helligkeit, im Testprotokoll „Slider-Modus“). |
| Gespeicherter Zustand | Ein/Aus, Pegel und Farbe, die das Gateway je Kanal und Gruppe führt; Grundlage für die Status-Objekte, für das Einschalten mit der gespeicherten Farbe und für eine Gruppenfarbe bei brennender Gruppe. |
| HCL, Auto/Manu | Human Centric Lighting: Helligkeit (und Farbtemperatur) nach einer Tageskurve. *Auto* = die Kurve stellt nach, *Manu* = von Hand übersteuert. |
| Einschaltwert Tag/Nacht | Pegel beim Einschalten, abhängig vom Objekt *Tag/Nacht*; 0 = letzter Dimmwert. |
| `v6` … `v15b` | Entwicklungsstände bis zum ersten PR-Stand (Testprotokoll, Abschnitt 1). |
| `rgbw-v2` | Stand nach dem Review, auf `v1dev` `493201d` neu aufgesetzt (Testprotokoll, Abschnitt 9). |

**Kürzel in den Dokumenten**

| Kürzel | Bedeutung | Wo |
|---|---|---|
| B1–B30 | Befunde zum Treiber DA4-M | [Testprotokoll](doc/RGBW-Testprotokoll.md), Abschnitt 2 |
| C1–C5 | mögliche Code-Änderungen nach der ersten Testrunde (entschieden 20.11.) | Testprotokoll, Abschnitt 4 |
| G1–G36 | Befunde im Ausgangscode und in der DALI-Bibliothek | [Befunde](doc/RGBW-Befunde-Ausgangscode.md) |
| F1–F4 | Vorschläge zum Ausgangscode | Befunde, Abschnitt 6 |
| S1–S4 | Fehler der Sperre im Ausgangscode (Teil von G4) | Befunde, G4 (in `v1dev` behoben; Beschreibung in der ersten Fassung, Fork-Stand `838280e`) |
| Plan Punkt 1–12 | Umbau nach der ersten Testrunde (`v14`) | Testprotokoll, Abschnitt 4 |
| Phase 0–8 (z. B. 3.9) | Schritte des Testablaufs `v13` | Testprotokoll, Abschnitt 4 |
| Testfall 1–14 | Grundtest seit `v6` | Testprotokoll, Abschnitt 5 |
| E, GR, BC, SP, AU, R | Tests Einzel-EVG, Gruppen, Broadcast, Sperre, Ausfall des Treibers, Neustart | Testprotokoll, Abschnitt 4 |
| RP1–RP10, ES1–ES7 | Hardwaretest nach dem Review, RP2040- bzw. ESP32-Gateway | Abschnitt 8.2, Testprotokoll Abschnitt 9 |
| N, H | Tests Tag/Nacht und HCL (ab `v15`) | Testprotokoll, Abschnitt 4 |
| KR, KT, T | Korrekturen B27/B28 (21.11.), Kurztest PR-Stand (23.11.), Schlusstest ohne Diagnose T1/T2 (21.11.) | Testprotokoll, Abschnitt 4 |
| SL, SH, HC | ältere Tests: Slider-Modus direkt bzw. über Home Assistant, HCL (`v11`/`v12`) | Testprotokoll, Abschnitt 3 |
