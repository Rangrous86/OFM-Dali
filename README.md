# OFM-Dali – RGBW-Erweiterung

*[English version](README.en.md)*

Dieser Fork erweitert das OpenKNX-DALI-Gateway (`OFM-Dali`, Gerät `GW-REG1-Dali`) um **RGBW**: Rot, Grün, Blau und Weiß über **ein 6-Byte-Objekt nach KNX DPT 251.600** (`DPT_Colour_RGBW`), wie es z. B. das MDT DALI-Control-Gateway anbietet. Angesteuert werden DALI-DT8-Treiber mit **einer** Kurzadresse je Leuchte (RGBW-Modus).

| | |
|---|---|
| **Stand** | `rgbw-v2`: PR-Stand nach dem Review vom 22.12.2026, Code-Commit `2f0afd5`, Branch `rgbw-v2` dieses Forks |
| **Basis** | `OpenKNX/OFM-Dali`, Branch `v1dev`, Commit `493201d` |
| **ETS-Applikation** | Die Versionsnummer legt das Geräteprojekt `GW-REG1-Dali` fest; sie ist nicht Teil dieses PR. Getestet mit einer lokal erzeugten 0.14 (`ReplacesVersions` bis 0.13). Das offizielle Release ist 0.12; ein Gerät mit 0.12 lässt sich direkt aktualisieren. |
| **Getestet** | 20.–22.12.2026 am RP2040-Gateway (`GW-REG1-Dali`, Tests RP1–RP10) und am ESP32-Gateway (REG1-LAN-TP-Dali, Tests ES1–ES5) mit fünf DA4-M als RGBW, RGB, Tc und DT6: Einzel-EVG, Gruppen (auch gemischt), Sperre, Gruppenfarbe an die Mitglieder, HCL. Alle bestanden ([Testprotokoll, Abschnitt 9](doc/RGBW-Testprotokoll.md#9-überarbeitung-nach-dem-review-rgbw-v2-und-hardwaretest-rp2040esp32)). Die Tests zum ersten PR-Stand vom November stehen in den Abschnitten 1–8 des Testprotokolls. |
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
| **Gruppenfarbe an die Mitglieder** (alle Farbtypen) | Nach einem Farbbefehl an eine Gruppe übernehmen die Mitglieder mit **demselben** Farbtyp die Farbe und melden sie in ihrem Farbstatus (RGBW, RGB/HSV mit Einzelstatus, TW auch aus HCL). Es wird nicht umgerechnet. Mitglieder mit anderem Farbtyp meldet das Gateway beim Start im Log; in der ETS erklärt eine Kontexthilfe am Farbtyp der Gruppe das Verhalten. |
| **Farbe nach relativem Dimmen** | `UP`/`DOWN` brechen einen laufenden Farbwechsel ab. Nach jedem relativen Dimmen sendet das Gateway deshalb die gespeicherte Farbe noch einmal (`ACTIVATE`); ein Farbwechsel direkt vor dem Dimmen erscheint nach dem Loslassen. Ergänzung zum relativen Dimmen aus `v1dev`, mit der Lösung aus dem ersten PR-Stand (B25). |
| **Sperre bei RGBW** | Gemeinsame Sperre wie bei allen Kanaltypen: Sie wirkt auf die Helligkeit, die Farbe bleibt im Treiber. Eine Farbe, die kurz vor dem Sperrbefehl noch im Sammelfenster liegt, wird noch ausgeführt; mit einem Sperrwert zusammen in einem Fade. |
| **Broadcast – Farbe RGBW** (neues Modul-Objekt) | Farbe und Pegel an alle Leuchten in einem Befehl, ohne Status und ohne den gespeicherten Zustand zu ändern, z. B. für Alarm- oder Blinklicht. |
| **HCL bei RGBW** | HCL-Helligkeit beim Einschalten und bei brennender Lampe über das Sammelfenster (ein Fade mit der Farbe, Status nachgeführt); die HCL-Farbtemperatur wird bei RGBW übersprungen. Rangfolge der Werte in Abschnitt 5. Getestet im ersten PR-Stand (H1–H5); im Stand `rgbw-v2` getestet: HCL an einer TW-Gruppe mit Weitergabe an das Mitglied (RP10, ES5). |
| **Konsolenbefehle** | `getCol`, `aastat`, `aaon`, `aawin` (Abschnitt 9). |

## 3. Was ist geändert?

**Für alle Kanaltypen** (kleine Korrekturen und Ergänzungen am Ausgangscode, alle in der PR-Beschreibung genannt; Einzelheiten in der [Gegenüberstellung](doc/RGBW-Gegenueberstellung.md), Abschnitt 7):

- Die Startwerte für „Einschalten mit letztem Wert“ sind DALI-Pegel für 100 % bzw. 10 % (vorher die Zahlen 100 und 10, also ≈ 1,5 % bzw. 0,1 %).
- *Rot/Grün/Blau absolut* setzt jetzt *RGB Farbe Status* und den jeweiligen Einzelstatus, wie *RGB Farbe*. Vorher blieben die Status-Objekte unverändert, eine Visualisierung zeigte die alte Farbe.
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
| *Dimmen relativ* | wie in `v1dev` (`UP`/`DOWN`, Pegelabfrage je Schritt und am Ende; *Heller* aus „aus“ startet beim Minimum, *Dunkler* bis zum Minimum schaltet aus). Ein offenes Sammelfenster geht vorher raus; vor der Abfrage am Ende die gespeicherte Farbe noch einmal mit `ACTIVATE` (B25) | Schalten Ein sofort, Dimmen % am Ende |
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
\1
- **Farbe direkt vor relativem Dimmen:** Kommt *Dimmen relativ* kurz nach einer Farbe (z. B. Taster gleich nach dem Farbwechsel), dimmt die Lampe zuerst in der alten Farbe und blendet nach dem Loslassen in die neue (B25).
- **Einschalten mit neuer Farbe aus „aus“:** Die Farbe blendet von der im Treiber gespeicherten Farbe über; bei niedrigem Pegel ist kurz eine Mischfarbe zu sehen (normgerecht). Ohne Mischfarbe: neue Farbe zuerst bei ausgeschalteter Lampe senden, dann einschalten.
- **Nach einem Neustart des Gateways** ist die Farbe bis zum ersten Farbtelegramm unbekannt (Ein/Aus und Pegel werden aus dem Treiber gelesen). Bis dahin geht beim Einschalten nur der Pegel.
- **Broadcast bei gemischten Anlagen:** Der Pegel von *Broadcast – Farbe RGBW* wirkt auch auf normale Dimm- und Schalttreiber; ihr Status wird dabei nicht nachgeführt (Vorschlag F3 in den [Befunden](doc/RGBW-Befunde-Ausgangscode.md)).
- **Szenen:** unverändert gegenüber dem Ausgangscode, der Treiber fährt Pegel und Farbe selbst an; mit RGBW nicht getestet. Szenenfarbe per Konfigurationstransfer ohne Weiß; Szenen im Treiber mit Pegel **und** Farbe speichern. Ein offenes Sammelfenster wird beim Szenenaufruf verworfen.
- **HCL:** mit `v15` angepasst (Farbtemperatur bei RGBW übersprungen, Helligkeit über das Sammelfenster, Vorrang vor Tag/Nacht) und im ersten PR-Stand getestet (H1–H5); im Stand `rgbw-v2` nur an einer TW-Gruppe getestet (RP10, ES5). HCL beachtet die Sperre nicht (G24, alle Kanaltypen); die frühere RGBW-Korrektur (H6) ist mit dem eigenen Sperrzweig entfallen. Nicht getestet: Kurve „Zeittabelle“. Die HCL-Farbtemperatur hat bei RGBW keine Wirkung. Die HCL braucht eine gültige Uhrzeit und den Standort, sonst meldet das Log jede Minute `Ungueltige Sonnenstandsdaten`. Ausgangscode, alle Kanaltypen: Nach *Manu* → *Auto* gilt beim ersten *Ein* bis zur nächsten vollen Minute noch der HCL-Wert vom Wechsel auf *Manu* (G23 in den [Befunden](doc/RGBW-Befunde-Ausgangscode.md)).
- **Treppenhauslicht:** RGBW ist mit Treppenlicht nicht zulässig, die ETS zeigt einen Fehler. Ein solcher Kanal läuft wie im Ausgangscode ohne RGBW-Behandlung. Treppenlicht mit RGBW kann bei Bedarf später kommen (Abschnitt 10, Ideen).
\1, an zwei Gateways (RP2040 und ESP32). Der Treiber muss die automatische Aktivierung können (DT8, ab Werk an; prüfen mit `aastat`).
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

### 8.1 Aufbau

| | |
|---|---|
| Hardware | `GW-REG1-Dali`, zwei DT8-RGBW-Treiber (DA4-M) an Kurzadresse 0 (A0) und 1 (A1) |
| DALI-Gruppen | A0 in Gruppe 0 und 1, A1 in Gruppe 0 und 2 → **G0** = A0 + A1, **G1** = nur A0, **G2** = nur A1 |
| ETS | A0, A1 als „DT8 – Farbe“, G0–G2 als „Farbig“, alle *Farbe ansteuern per* = RGBW, *Helligkeit bei RGBW* = über Objekt; Tag-Einschaltwert 100 %, Fade-Zeit 1 s |
| Senden | ETS-Gruppenmonitor (*Wert schreiben*) oder Home Assistant (`knx.send`, KNX-Licht mit `rgbw_color` und `brightness`) |
| Beobachten | Leuchte, ETS-Gruppenmonitor, serielle Konsole (Log-Level *Debug*) |
| Für N und H | *Dali-GW → Allgemein*: *Tag/Nacht Objekt* = „0=Tag / 1=Nacht“. *HCL Kurven → Kurve 1*: „Sonnen Auf-/Untergang“, *Helligkeit* aktiv (20–100 %), *Farbtemperatur* aktiv (2700–5000 K, um das Überspringen zu prüfen). A0: Einschaltwert Tag 100 %, Nacht 10 %, *HCL aktivieren* = Ja, Kurve 1, *HCL anwenden* = „Auch wenn eingeschaltet ist“. A1: wie A0, aber ohne HCL. Für H6: A0 mit Sperre, *Bei Entsperren vorherigen Zustand wiederherstellen* = Ja, *Verhalten bei Sperren* = Anschalten (H6a) bzw. Ausschalten (H6b) |

Gruppenadressen im Testaufbau:

| Objekt | A0 | A1 | G0 | G1 | G2 |
|---|---|---|---|---|---|
| Schalten | 20/0/0 | 20/0/8 | 20/0/15 | 20/0/22 | 20/0/29 |
| Schalten Status | 20/0/4 | 20/0/12 | 20/0/16 | 20/0/23 | 20/0/30 |
| Dimmen relativ | 20/0/6 | 20/0/14 | 20/0/17 | 20/0/24 | 20/0/31 |
| Dimmen absolut | 20/0/1 | 20/0/9 | 20/0/18 | 20/0/25 | 20/0/32 |
| Dimmen Status | 20/0/5 | 20/0/13 | 20/0/19 | 20/0/26 | 20/0/33 |
| Farbe RGBW | 20/0/2 | 20/0/10 | 20/0/20 | 20/0/27 | 20/0/34 |
| Farbe RGBW Status | 20/0/3 | 20/0/11 | 20/0/21 | 20/0/28 | 20/0/35 |
| Sperren | 20/0/40 | 20/0/41 | 20/0/42 | 20/0/43 | 20/0/44 |

Broadcast: Schalten 20/0/36, Dimmen absolut 20/0/37, Farbe RGBW 20/0/38, Zurück 20/0/39.

Für N und H: Tag/Nacht 20/0/45 (Objekt 23), HCL Kurve 1 Farbtemperatur 20/0/49 und Helligkeit 20/0/50 (zum Beobachten), Uhrzeit/Datum 0/0/4 (Objekt 4, DPT 19.001). Die HCL braucht eine gültige Uhrzeit: Ein Zeitgeber muss sie senden **und** Leseanfragen beantworten, denn das Gateway liest 0/0/4 nach jedem Neustart. Im Test hat das eine Home-Assistant-Automation übernommen. Ohne Uhrzeit meldet das Log jede Minute `Ungueltige Sonnenstandsdaten`.

### 8.2 Testablauf

Jeder Test: vorher beschreiben, was gesendet wird und was als bestanden gilt; dann senden. Erwartete Logzeilen in `code`.

| # | Senden | Bestanden, wenn |
|---|---|---|
| E1 | A0 aus; Rot, 20 ms später 50 % | **eine** Zeile `RGBW: level 229 with temporary colour (one fade)`, Lampe rot ≈ 50 % in einem Fade |
| E2 | Farbe allein, Lampe an | `RGBW: colour (ACTIVATE)`, Pegel bleibt |
| E3 | Helligkeit allein, Lampe an | `RGBW: level N`, Farbe bleibt |
| E4 | Aus, dann Farbe | `colour for a switched-off channel, lamp stays off (ACTIVATE)`, Lampe bleibt dunkel, *Schalten Status* bleibt Aus; danach *Ein*: direkt in der neuen Farbe |
| E5 | Farbe, sofort *Heller*, Stopp | nach dem Dimmen `RGBW: colour again after relative dimming`, am Ende die neue Farbe; Stopp erst nach dem Maximum: `RGBW: dimming already ended, stop ignored` |
| E6 | Aus, dann *Heller* | *Schalten Status* Ein sofort (nicht erst beim Stopp) |
| E7 | Home Assistant: aus, dann Farbe + 50 % | **eine** Zeile `level 229 with temporary colour (one fade)` |
| GR1 | G0 Ein, G0 Farbe allein, G0 Helligkeit allein | Ein ohne Farbe (noch unbekannt); dann jeweils **eine** Zeile mit Farbe **und** Pegel |
| GR2 | Farbe an G2, danach Farbe an G0 | A1 folgt zuerst G2, dann wieder G0 |
| GR3 | A0 einzeln umstellen, danach Helligkeit an G0 | A0 kehrt zur Gruppenfarbe zurück |
| GR4 | G0 aus, Farbe, Ein | dunkel beim Farbwechsel, beim Einschalten direkt die neue Farbe |
| BC1 | *Broadcast Schalten* Aus/Ein, *Broadcast Dimmen* 30 % | nur `DAPC` an alle, keine Farbe |
| BC2 | *Broadcast – Farbe RGBW* Rot | Farbe an `0xFF`, `DAPC` an `0xFE`, **kein** Status |
| BC3 | Blinken (Rot / alles 0), dann *Zurück* | während des Blinkens kein Status; danach alle im Zustand von vorher, ohne Mischfarbe |
| BC4 | *Broadcast – Farbe RGBW*, *Broadcast Schalten* Aus, *Zurück* | Lampen bleiben aus (*Schalten* ist endgültig) |
| SP1 | Sperre mit *Ausschalten*/*Anschalten*, wiederherstellen = Nein | aus beim Sperren, *Ein* während der Sperre wird ignoriert (`is locked`), Einschaltwert beim Entsperren |
| SP2 | Sperre mit *Fester Wert* 50 %, wiederherstellen = Ja; während der Sperre Farbe + Helligkeit | 50 % beim Sperren; während der Sperre nur `locked, stored for the unlock`; beim Entsperren **ein** Befehl mit dem gespeicherten Zustand |
| SP3 | Gruppensperre mit eigenen Werten | die Gruppe nutzt ihre eigenen Parameter |
| AU1 | Power On / Failure „Inaktiv“; Versorgung bzw. DALI-Bus des Treibers kurz trennen | Lampe kommt mit letztem Pegel und letzter Farbe zurück bzw. bleibt unverändert |
| R1 | Gateway neu starten (`restart`) bei brennender Lampe, danach Farbe | Lampe unverändert; Ein/Aus und Pegel gemeldet; erste Farbe mit `ACTIVATE`, Pegel bleibt |
| N1 | *Tag/Nacht* auf Nacht, dann *Ein* | `Turning on night value`, Lampe mit Nachtwert und gespeicherter Farbe in einem Fade. N2 entsprechend mit Tag |
| H1–H6 | HCL (Helligkeit und Farbtemperatur aktiv, Auto): *Ein*, Nachführung bei brennender Lampe, Farbe (→ Manu), *Aus* (→ Auto); Sperre (H6) | HCL-Pegel statt Tagwert; Nachführung als `RGBW: level N`; Farbtemperatur nur `RGBW: colour temperature skipped`; H6 (Sperre mit „wiederherstellen“): Lampe bleibt während der Sperre aus, beim Entsperren der aktuelle HCL-Pegel (Ablauf im Testprotokoll) |

**Ergebnis 21.11.2026 (`v14b`):** alle Tests bis R1 bestanden, auch der Schlusstest mit der Firmware ohne Diagnose. **22.11.2026 (`v15`/`v15b`):** N1, N2, H1–H5, H6a, H6b bestanden. **23.11.2026 (PR-Stand):** Kurztest KT1–KT4 bestanden. **27.11.2026 (ETS angeglichen):** Test O1 bestanden. Logs und Einzelheiten: [Testprotokoll](doc/RGBW-Testprotokoll.md).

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

Wichtige Logzeilen: `Color absolute`, `RGBW: level N with temporary colour (one fade)`, `RGBW: group colour with the group level N (one fade)`, `RGBW: colour (ACTIVATE)`, `RGBW: colour for a switched-off channel, lamp stays off (ACTIVATE)`, `RGBW: off`, `RGBW: colour again after relative dimming`, `RGBW: locking`/`unlocking`, `RGBW: stored state sent again`, `Broadcast RGBW: …`, `Broadcast back: …`, `RGBW: colour temperature skipped (N K)`, `RGBW: locked, HCL level stored for the unlock` bzw. `… ignored`.

## 10. Offen

**Offen:**
- Regression der anderen Farbtypen (HSV, RGB, TW, xyY) und Kanaltypen auf Hardware.
- Szenen mit Farbe (KNX-Szenen und im Treiber gespeicherte Szenen) mit RGBW testen.
- Szenen insgesamt überarbeiten: Heute werden DALI-Szenen 1:1 durchgereicht; nach einer Szene kennt das Gateway die angefahrenen Werte nicht, alle Status bleiben auf dem alten Wert. Betrifft alle Kanaltypen, deshalb nicht Teil dieser Erweiterung (Vorschlag F4 in den [Befunden](doc/RGBW-Befunde-Ausgangscode.md)).
- Andere Treiber als der DA4-M.

**Ideen, bewusst zurückgestellt:**
- Treppenhauslicht mit RGBW (Farbe beim Einschalten, Sammelfenster). Mit Absicht nicht in dieser Version; bei Bedarf in einer späteren Version.

**Für den Maintainer:** Abstimmung zur RGBW-Erweiterung in der [Gegenüberstellung](doc/RGBW-Gegenueberstellung.md), Abschnitt 7; Befunde und Vorschläge zum Ausgangscode und zur DALI-Bibliothek in [RGBW-Befunde-Ausgangscode.md](doc/RGBW-Befunde-Ausgangscode.md).

## 11. Weitere Dokumente

| Dokument | Inhalt |
|---|---|
| [doc/RGBW-Gegenueberstellung.md](doc/RGBW-Gegenueberstellung.md) | Änderungen am Code: ersetzte Stellen, Neues, Vorher/Nachher, wieder Entferntes, ETS und Speicher, vollständiges Diff |
| [doc/RGBW-Testprotokoll.md](doc/RGBW-Testprotokoll.md) | Versionsverlauf, Befunde zum Treiber (B1–B29), alle Testrunden mit Logs |
| [doc/RGBW-Befunde-Ausgangscode.md](doc/RGBW-Befunde-Ausgangscode.md) | Befunde im Ausgangscode und in der Bibliothek, für den Maintainer |
| [doc/README-Arbeitsfassung-2026-11-21.md](doc/README-Arbeitsfassung-2026-11-21.md) | Archiv: Arbeitsfassung dieser README vom 21.11.2026 |
| [doc/README-Rohfassung-2026-11-16.md](doc/README-Rohfassung-2026-11-16.md) | Archiv: Rohfassung vom 16.11.2026 |
| [doc/Applikationsbeschreibung-Dali.md](doc/Applikationsbeschreibung-Dali.md) | Applikationsbeschreibung des Gateways, mit neuem Abschnitt RGBW |

**Pull Request** gegen `OpenKNX/OFM-Dali` (Basis `v1dev`) erst nach ausdrücklicher Freigabe.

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
| Ausgangscode | Stand von `OpenKNX/OFM-Dali`, Branch `v1dev`, Commit `a120578`, auf dem diese Erweiterung aufbaut. |
| DPT 251.600 | KNX-Datentyp „RGBW“: vier Werte (R, G, B, W) mit je einem Gültigkeitsbit, 6 Byte. |
| Gültigkeitsbits | Geben an, welche der vier Farbwerte im Telegramm gelten (Byte 5, Abschnitt 1). |
| Sammelfenster | Zeit (Standard 80 ms, `aawin`), die das Gateway nach einem Farb- oder Helligkeitstelegramm auf das zweite wartet, um beides als **einen** Befehl zu senden. |
| Helligkeit bei RGBW | Parameter: *Über Objekt „Dimmen absolut“* (Farbe = nur Mischung) oder *Aus dem RGBW-Wert* (größter Kanal = Helligkeit, im Testprotokoll „Slider-Modus“). |
| Gespeicherter Zustand | Ein/Aus, Pegel und Farbe, die das Gateway je Kanal und Gruppe führt; Grundlage für *Broadcast – Zurück* und das Entsperren mit „wiederherstellen“. |
| HCL, Auto/Manu | Human Centric Lighting: Helligkeit (und Farbtemperatur) nach einer Tageskurve. *Auto* = die Kurve stellt nach, *Manu* = von Hand übersteuert. |
| Einschaltwert Tag/Nacht | Pegel beim Einschalten, abhängig vom Objekt *Tag/Nacht*; 0 = letzter Dimmwert. |
| `v6` … `v15b` | Entwicklungsstände der Firmware (Testprotokoll, Abschnitt 1). |

**Kürzel in den Dokumenten**

| Kürzel | Bedeutung | Wo |
|---|---|---|
| B1–B29 | Befunde zum Treiber DA4-M | [Testprotokoll](doc/RGBW-Testprotokoll.md), Abschnitt 2 |
| C1–C5 | mögliche Code-Änderungen nach der ersten Testrunde (entschieden 20.11.) | Testprotokoll, Abschnitt 4 |
| G1–G24 | Befunde im Ausgangscode und in der DALI-Bibliothek | [Befunde](doc/RGBW-Befunde-Ausgangscode.md) |
| F1–F4 | Vorschläge zum Ausgangscode | Befunde, Abschnitt 5 |
| S1–S4 | Fehler der Sperre im Ausgangscode (Teil von G4) | Befunde, G4 |
| Plan Punkt 1–12 | Umbau nach der ersten Testrunde (`v14`) | Testprotokoll, Abschnitt 4 |
| Phase 0–8 (z. B. 3.9) | Schritte des Testablaufs `v13` | Testprotokoll, Abschnitt 4 |
| Testfall 1–14 | Grundtest seit `v6` | Testprotokoll, Abschnitt 5 |
| E, GR, BC, SP, AU, R | Tests Einzel-EVG, Gruppen, Broadcast, Sperre, Ausfall des Treibers, Neustart | Abschnitt 8.2, Testprotokoll |
| N, H | Tests Tag/Nacht und HCL (ab `v15`) | Abschnitt 8.2, Testprotokoll |
| KR, KT, T | Korrekturen B27/B28 (21.11.), Kurztest PR-Stand (23.11.), Schlusstest ohne Diagnose T1/T2 (21.11.) | Testprotokoll, Abschnitt 4 |
| SL, SH, HC | ältere Tests: Slider-Modus direkt bzw. über Home Assistant, HCL (`v11`/`v12`) | Testprotokoll, Abschnitt 3 |
