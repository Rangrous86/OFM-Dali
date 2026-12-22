# RGBW-Gegenüberstellung: Ausgangscode ↔ RGBW-Erweiterung (Stand `rgbw-v2`)

Diese Gegenüberstellung zeigt, **was am Code geändert ist**: welche Dateien neu sind, welche Stellen des Ausgangscodes ersetzt wurden, was neu hinzugekommen ist und was gegenüber dem ersten Stand des Pull-Requests nach dem Review weggefallen ist. Funktion und Bedienung beschreibt die [README](../README.md), den Verlauf und die Tests das [Testprotokoll](RGBW-Testprotokoll.md) (Hardwaretest nach dem Review: [Abschnitt 9](RGBW-Testprotokoll.md#9-überarbeitung-nach-dem-review-rgbw-v2-und-hardwaretest-rp2040esp32)), Befunde im Ausgangscode die Datei [RGBW-Befunde-Ausgangscode.md](RGBW-Befunde-Ausgangscode.md). Begriffe und Kürzel erklärt die [README, Abschnitt 12](../README.md#12-begriffe-und-kürzel).

| | |
|---|---|
| **Vergleichsbasis** | `OpenKNX/OFM-Dali`, Branch `v1dev`, Commit `493201d` |
| **Neuer Stand** | Fork `Rangrous86/OFM-Dali`, Branch `rgbw-v2`, Commit `6ee8b33`. Commits siehe [Testprotokoll, Abschnitt 9.1](RGBW-Testprotokoll.md#91-stand-und-änderungen) |
| **Firmware / ETS** | getestet mit `GW-REG1-Dali` `v1dev` (`e6f8d2f`), lokal mit Applikationsversion 0.14 (`ReplacesVersions` bis 0.13). Die Versionsänderung gehört in das Geräteprojekt und ist nicht Teil dieses PR |
| **Bibliothek** | `OpenKNX/dali` **unverändert** |
| **Erster PR-Stand** | Fork `v1dev`, Commit `838280e` (Code `v15b` auf Basis `a120578`); die Gegenüberstellung dazu steht [dort](https://github.com/Rangrous86/OFM-Dali/blob/838280eca557df94751789d740f3f65e811e387e/doc/RGBW-Gegenueberstellung.md) |

## Inhalt

1. [Überblick der Dateien](#1-überblick-der-dateien)
2. [Ersetzte Stellen im Ausgangscode](#2-ersetzte-stellen-im-ausgangscode)
3. [Neu hinzugekommen](#3-neu-hinzugekommen)
4. [Vorher/Nachher an den wichtigsten Stellen](#4-vorhernachher-an-den-wichtigsten-stellen)
5. [Gegenüber dem ersten PR-Stand entfernt oder geändert](#5-gegenüber-dem-ersten-pr-stand-entfernt-oder-geändert)
6. [ETS-Applikation und Speicherlayout](#6-ets-applikation-und-speicherlayout)
7. [Offen und Abstimmung zur RGBW-Erweiterung](#7-offen-und-abstimmung-zur-rgbw-erweiterung)
8. [Anhang A: `src/RgbwHelper.h`](#anhang-a-srcrgbwhelperh)
9. [Anhang B: vollständiges Diff](#anhang-b-vollständiges-diff)

## 1. Überblick der Dateien

| Datei | Art | Was |
|---|---|---|
| `src/RgbwHelper.h` | **neu** | Reine Hilfsfunktionen für DPT 251.600 ohne Arduino-Abhängigkeit (Anhang A) |
| `test/test_rgbw_helper.cpp` | **neu** | Host-Test für `RgbwHelper.h`: `g++ -std=c++17 -I src test/test_rgbw_helper.cpp` |
| `src/Baggages/Help_de/DGW-Gruppe-Farbtyp.md` | **neu** | Kontexthilfe in der ETS: welche Mitglieder die Gruppenfarbe übernehmen |
| `src/DaliChannel.cpp` / `.h` | geändert | RGBW-Zweig je Kanal und Gruppe (Sammelfenster, Senden, Status, Slider-Modus, HCL, Farbe vor der Sperre); Gruppenfarbe an die Mitglieder; Status bei *Rot/Grün/Blau absolut*; Startwerte „letzter Wert“ |
| `src/DaliModule.cpp` / `.h` | geändert | Broadcast *Schalten* über `broadcastOn`/`broadcastOff`, neu *Broadcast Farbe RGBW*, Szenen verwerfen offene Fenster, Konsolenbefehle |
| `src/DaliModule.share.xml` | geändert | Farbtyp RGBW (3 Bit), Parametertyp *Helligkeit bei RGBW*, Broadcast-Objekt *Farbe RGBW* |
| `src/DaliModule.single.templ.xml` | geändert | Einzel-EVG: `colorType` verschoben, *Helligkeit bei RGBW*, zwei Objekt-Referenzen, Fehlermeldung RGBW + Treppenlicht, Szenen-Farbspalte auch bei RGBW, Kontexthilfe an der Gruppenspalte, Text *Verhalten bei Sperre*, Reihenfolge der Blöcke |
| `src/DaliModule.group.templ.xml` | geändert | Gruppe: wie Einzel-EVG, dazu Tippfehler „rlativ“ und Kontexthilfe am Farbtyp |
| `doc/Applikationsbeschreibung-Dali.md` | geändert | Kopf: Infrarot-Text der Vorlage durch DALI ersetzt; neuer Abschnitt RGBW am Ende |

```
 doc/Applikationsbeschreibung-Dali.md       | 104 ++++++++---
 src/Baggages/Help_de/DGW-Gruppe-Farbtyp.md |   9 +
 src/DaliChannel.cpp                        | 482 ++++++++++++++++++++++++++++++++++++++++++++++++-
 src/DaliChannel.h                          |  55 +++++-
 src/DaliModule.cpp                         | 246 ++++++++++++++++++++++++-
 src/DaliModule.group.templ.xml             |  43 +++--
 src/DaliModule.h                           |   8 +
 src/DaliModule.share.xml                   |  12 +-
 src/DaliModule.single.templ.xml            | 145 ++++++++-------
 src/RgbwHelper.h                           | 150 +++++++++++++++
 test/test_rgbw_helper.cpp                  | 136 ++++++++++++++
 11 files changed, 1276 insertions(+), 114 deletions(-)
```

**Grundsatz:** Der Ausgangscode bleibt für die anderen Kanal- und Farbtypen weitgehend unverändert. Die RGBW-Logik hängt sich mit `if (isRgbw())` an die bestehenden Stellen an; der bisherige Weg steht jeweils im `else`. `isRgbw()` ist bei Treppenlicht immer falsch, ein solcher Kanal läuft also ganz über den Ausgangscode. Für **alle** Kanal- bzw. Farbtypen gelten nur die in Abschnitt 2 und 3 mit „alle“ markierten Stellen; sie sind in Abschnitt 7 zusammengefasst und in der PR-Beschreibung genannt.

## 2. Ersetzte Stellen im Ausgangscode

Alle Zeilen, die im Ausgangscode entfernt oder ersetzt wurden. Alles andere im Diff ist neu hinzugefügt.

| Stelle | Vorher (Ausgangscode) | Nachher | Gilt für |
|---|---|---|---|
| `DaliChannel::handleSwitchNormal`, Ein | `daliMaster.sendArc(onValue)` | RGBW: `rgbwRequestLevel(onValue)` (Sammelfenster, dann temporäre Farbe + `DAPC`) | RGBW |
| `DaliChannel::handleSwitchNormal`, Aus | `daliMaster.sendArc(0)` | RGBW: `rgbwOff()` (`DAPC 0`, Fenster verworfen) | RGBW |
| `DaliChannel::koHandleDimmAbs` | `daliMaster.sendArc(arc)` | RGBW: `rgbwOff()` bzw. `rgbwRequestLevel(arc)` | RGBW |
| `DaliChannel::sendColor()` | ohne Parameter | `sendColor(bool activate = true)`; RGBW-Zweig vorab (`sendColorAsRGBW`, mit oder ohne `ACTIVATE`) | RGBW |
| `DaliChannel.h`, `currentColor[4]` | nicht initialisiert | `= {0, 0, 0, 0}` | alle (nur Initialisierung) |
| `DaliChannel.h`, `_lastDayValue` / `_lastNightValue` | `100` / `10` (als DALI-Pegel gelesen: ≈ 1,5 % / 0,1 %) | `percentToArc(100)` / `percentToArc(10)` | **alle** |
| `DaliModule::koHandleSwitch` (Broadcast) | `sendArc(BroadcastAddress, value ? 0xFE : 0x00)` | `broadcastOn()` / `broadcastOff()`: gleicher `DAPC`, vorher offene RGBW-Fenster verwerfen | alle (Verhalten gleich) |
| `DaliChannel::setDimmState`, `setGroupState` (Schalten) | ausstehende Endabfrage nach dem relativen Dimmen bleibt bestehen | `dropLevelQuery()` vorab: Endabfrage verwerfen, Antwort einer laufenden Abfrage ignorieren (Befund G35) | **alle** |
| `DaliChannel::loopQueryLevel`, regelmäßige Abfrage | startet unabhängig von der Endabfrage | wartet, solange die Endabfrage aussteht | **alle** |
| `DaliChannel::processInputKo`, Kommentar | „read-only … never received as input here“ | „handed to us when we write them ourselves and are ignored here“ (die Status-Objekte kommen hier an, wenn das Gateway sie selbst schreibt) | Kommentar |
| `DaliChannel::useHclTemperature`, Kommentar | „colour temperature“ | „color temperature“ (Schreibweise im Projekt) | Kommentar |
| `DaliChannel::koHandleColor`, Leerzeile | Leerzeichen am Zeilenende | entfernt | – |

Ersetzte Stellen in der ETS-Applikation und in der Applikationsbeschreibung stehen in Abschnitt 6.

## 3. Neu hinzugekommen

### 3.1 `DaliChannel`

| Funktion / Mitglied | Zweck | Gilt für |
|---|---|---|
| `isRgbw()` | Kanal oder Gruppe mit *Farbe ansteuern per = RGBW*, nicht bei Treppenlicht | RGBW |
| `handleColorRGBW(ko)` | Farbtelegramm dekodieren (Gültigkeitsbits; Gruppe: immer vollständige Farbe), Slider-Modus, alles 0 = aus, Status. Gibt zurück, ob die Farbe an die Mitglieder weitergegeben wird | RGBW |
| `rgbwRequestLevel`, `rgbwRequestColor`, `rgbwStartWindow`, `loopRgbwWindow`, `rgbwFlush`, `rgbwCancel` | **Sammelfenster** (`_win…`, Standard 80 ms): Farbe und Pegel innerhalb des Fensters gehen als **ein** Befehl raus. `rgbwFlush` entscheidet: temporäre Farbe + `DAPC`, `ACTIVATE` oder nur `DAPC` (Gruppe / Einzel-EVG / aus); geht dabei die Gruppenfarbe raus, auch mit einem Pegelbefehl, übernehmen sie die Mitglieder (ES7a) | RGBW |
| `_colorSent`, `_dimmColorPending` | merken, ob der Treiber die gespeicherte Farbe zuletzt vom Gateway bekommen hat (gelöscht bei Szene, Broadcast, Aus) und ob sie nach dem relativen Dimmen noch nachzusenden ist (ES7b, ES7c) | RGBW |
| `dropLevelQuery()` | verwirft die Endabfrage nach dem relativen Dimmen, wenn ein neuer Befehl kommt (Befund G35) | **alle** |
| `rgbwOff()` | `DAPC 0`, Fenster verwerfen | RGBW |
| `rgbwStoredLevel()`, `rgbwOnValue()` | Pegel für eine Gruppenfarbe bei brennender Lampe: der letzte Pegel, sonst der Einschaltwert (HCL-Helligkeit vor Tag/Nacht, bei 0 der letzte Tag-/Nachtwert, wie `handleSwitchNormal`) | RGBW |
| `rgbwSliderMode()`, `rgbwArcFromColor()`, `rgbwSliderStatus()`, `_mix` | *Helligkeit bei RGBW = aus dem RGBW-Wert*: größter Kanal = Helligkeit, Mischung als Farbe, Status = Mischung × Pegel | RGBW |
| `sendRgbwState()` | 6-Byte-Status `[R,G,B,W,0x00,0x0F]` direkt in den Objektspeicher (nur bei Änderung), weil `sendKoStateOnChange` keinen 6-Byte-DPT kann | RGBW |
| `sendColorAsRGBW(r, g, b, w, activate)` | DALI: DTR0–2 + `SET TEMPORARY RGB DIMLEVEL` (235), DTR0–2 + `SET TEMPORARY WAF DIMLEVEL` (236, Amber/Freecolour = MASK), optional `ACTIVATE` (226) | RGBW |
| `koHandleLock` | ein offenes Sammelfenster wird vor dem Sperrverhalten ausgeführt; folgt ein Sperrpegel, geht eine Farbe aus dem Fenster als temporäre Farbe mit diesem `DAPC` (ein Fade, B30); ebenso eine Farbe, die nach dem relativen Dimmen noch nachzusenden ist. Bei einer Gruppe übernehmen sie die Mitglieder | RGBW |
| `koHandleDimmRel` | offenes Fenster vorher senden; *Schalten Status* sofort bei *Heller* aus Aus (Befund G16) | RGBW |
| `loopDimming`, Endabfrage nach dem relativen Dimmen | unmittelbar vor der Abfrage des Endpegels aus `v1dev` die gespeicherte Farbe mit `ACTIVATE` (`sendColor(true)`), weil `UP`/`DOWN` einen laufenden Farb-Fade abbrechen (B25). Ergänzung zum relativen Dimmen aus `v1dev` für RGBW, mit der Lösung aus dem ersten PR-Stand; nur wenn `_dimmColorPending` gesetzt und kein Sammelfenster offen ist. Ein folgender Pegelbefehl nimmt die Farbe mit, *Aus* verwirft sie | RGBW |
| `koHandleScene`, `setGroupState` (beide) | offenes Fenster verwerfen (Szene bzw. Gruppenbefehl hat den Treiber schon gestellt); bei einer Szene an eine Gruppe auch für ihre RGBW-Mitglieder | RGBW |
| `setTemperature` | bei RGBW übersprungen, Log `RGBW: color temperature skipped` | RGBW |
| `setBrightness` (HCL bei brennender Lampe) | bei RGBW wie *Dimmen absolut* über das Sammelfenster, `setDimmState` | RGBW |
| `setDimmState`, `updateCurrentDimmValue` | Slider-Status nachführen; bei RGBW der 6-Byte-Farbstatus statt des 3-Byte-Werts | RGBW |
| `groupColorType()`, `sendColorToMembers()`, `setGroupColor()`, `copyKoState()` | **Gruppenfarbe an die Mitglieder:** nach einem Farbbefehl an die Gruppe übernehmen Mitglieder mit **demselben** Farbtyp `currentColor` und den Farbstatus (RGBW: eigener Status, offenes Fenster verworfen; RGB/HSV: RGB- und Einzelstatus; TW, xyY: Farbstatus). Keine Umrechnung zwischen Farbtypen. Aufgerufen in `koHandleColor`, `koHandleColorAbs`, `setTemperature` (auch HCL) und nach dem relativen Farbdimmen (`updateCurrentDimmValue`) | **alle Farbtypen** |
| `setGroups` | Warnung im Log, wenn ein EVG in einer Farbgruppe einen anderen Farbtyp hat | **alle Farbtypen** |
| `koHandleColorAbs` | setzt *RGB Farbe Status* und *Rot/Grün/Blau Status* wie `handleColorRGB` (Befund G28) | **alle** mit *Rot/Grün/Blau absolut* |

### 3.2 `DaliModule`

| Funktion | Zweck |
|---|---|
| `broadcastOn()` / `broadcastOff()` | Broadcast *Schalten*: nur `DAPC` (keine Farbe), offene Fenster verwerfen |
| `koHandleBroadcastRgbw()` | *Broadcast Farbe RGBW* (Modul-Objekt 6): temporäre Farbe an `0xFF` + `DAPC` an `0xFE` (ein Fade), kein Status, gespeicherte Zustände bleiben; alle 0 = `DAPC 0` |
| `rgbwCancelAll()` | offene Fenster aller RGBW-Kanäle und -Gruppen verwerfen (Broadcast, Szene) |
| `processGlobalKo` | neuer Fall für das Broadcast-Objekt |
| `koHandleScene` | `rgbwCancelAll()` vor der Szene |
| Konsole: `cmdHandleGetCol`, `cmdHandleAaStat`, `cmdHandleAaOn`, `rgbwQueryGearFeatures`, `aawin` | `getCol` (Farbwerte des Treibers lesen, Diagnose), `aastat`/`aaon` (automatische Aktivierung lesen/dauerhaft einschalten), `aawin` (Sammelfenster in ms) |

### 3.3 `RgbwHelper.h`

`decode` (Gültigkeitsbits), `isOff`, `encode` (Status), `daliLevel` (255 → 254), `maxChannel`, `normalise`, `scale`, `percentFromAmplitude`, `amplitudeFromPercent` (Slider-Modus, Broadcast RGBW). `knxFromDaliLevel` und `colorFromDriver` werden nur vom Host-Test benutzt; sie sind als vorbereitete Helfer für eine Farbabfrage beim Treiber behalten (z. B. bei F4) und kosten als `inline` ungenutzt keinen Speicher. Gegenüber dem ersten PR-Stand nur die Schreibweise „color“ in Namen und Kommentaren; der Bibliotheksname `DPT_Colour_RGBW` bleibt.

## 4. Vorher/Nachher an den wichtigsten Stellen

### 4.1 `koHandleColor`

Vorher:

```cpp
    switch(colorType)
    {
        ...
        case PT_colorType_XYY:
            handleColorXYY(ko);
            break;
    }

    if(!currentState)
        setDimmState(_onDay, true, true); // TODO get real
```

Nachher (HSV/RGB/TW/xyY unverändert, dazu die Weitergabe an die Mitglieder):

```cpp
        case PT_colorType_RGBW:
            if (handleColorRGBW(ko))
                sendColorToMembers();
            return; // switching and status objects are handled in handleColorRGBW
    }
    sendColorToMembers();

    if(!currentState)
        setDimmState(_onDay, true, true); // TODO get real
```

### 4.2 `handleSwitchNormal` und `koHandleDimmAbs`

Vorher:

```cpp
    daliMaster.sendArc(_channelIndex, onValue, _isGroup);   // Ein
    daliMaster.sendArc(_channelIndex, 0x00, _isGroup);      // Aus
    daliMaster.sendArc(_channelIndex, arc, _isGroup);       // Dimmen absolut
```

Nachher:

```cpp
    if (isRgbw())
        rgbwRequestLevel(onValue); // collection window, then (temporary color +) DAPC
    else
        daliMaster.sendArc(_channelIndex, onValue, _isGroup);
    ...
    if (isRgbw()) rgbwOff(); else daliMaster.sendArc(_channelIndex, 0x00, _isGroup);
    ...
    if (isRgbw())
    {
        if (arc == 0) rgbwOff(); else rgbwRequestLevel(arc);
    }
    else
        daliMaster.sendArc(_channelIndex, arc, _isGroup);
    setDimmState(arc, true, true);
```

Der Ein/Aus-Merker, der Einschaltwert (HCL vor Tag/Nacht, 0 = letzter Wert) und die Weitergabe an die Gruppenmitglieder kommen unverändert aus `v1dev`.

### 4.3 `koHandleLock`

Der gemeinsame Weg aus `v1dev` gilt auch für RGBW. Neu ist nur ein Block vor dem Sperrverhalten, der ein noch offenes Sammelfenster und eine nach dem relativen Dimmen noch nachzusendende Farbe behandelt (wie ein Befehl, der bei DT6 vor der Sperre angekommen wäre):

```cpp
    if (isRgbw() && (_winPending || _dimmColorPending))
    {
        if (behave != PT_lock_no && (_winColor || _dimmColorPending) && !RgbwHelper::isOff(currentColor))
        {
            // the lock behaviour sends a level next: the color goes as temporary color and is
            // activated by that DAPC (one fade). A separate ACTIVATE would be cut off by the DAPC.
            sendColor(false);
            rgbwCancel();
            _colorSent = true;
            sendColorToMembers();
        }
        else if (_winPending)
        {
            rgbwFlush();
        }
    }
```

### 4.4 `sendColor`

Vorher: immer drei Kanäle (RGB, ggf. aus HSV), je nach *Farbe übertragen per* als RGB-Pegel oder xy. Nachher:

```cpp
void DaliChannel::sendColor(bool activate)
{
    ...
    if (colorType == PT_colorType_RGBW)
    {
        if (rgbwSliderMode() && !RgbwHelper::isOff(_mix))
            sendColorAsRGBW(_mix[0], _mix[1], _mix[2], _mix[3], activate); // mix only, the brightness goes as level
        else
            sendColorAsRGBW(currentColor[0], currentColor[1], currentColor[2], currentColor[3], activate);
        return;
    }
    ... // bisheriger Weg für HSV/RGB/xyY
```

### 4.5 `koHandleColorAbs` (*Rot/Grün/Blau absolut*)

Vorher: Farbe gespeichert und gesendet, kein Status. Nachher zusätzlich (wie in `handleColorRGB`):

```cpp
    uint32_t value = ((uint32_t)currentColor[0] << 16) | ((uint32_t)currentColor[1] << 8) | currentColor[2];
    sendKoStateOnChange(DGW_Kocolor_rgb_state, value, Dpt(232, 600));
    sendKoStateOnChange(DGW_Kocolor_red_state, currentColor[0], Dpt(5, 4));
    sendKoStateOnChange(DGW_Kocolor_green_state, currentColor[1], Dpt(5, 4));
    sendKoStateOnChange(DGW_Kocolor_blue_state, currentColor[2], Dpt(5, 4));
    ...
    sendColorToMembers();
```

### 4.6 Broadcast *Schalten* (`DaliModule::koHandleSwitch`)

Vorher:

```cpp
    daliMaster.sendArc(BroadcastAddress, value ? 0xFE : 0x00, true);
```

Nachher (gleicher Befehl, vorher offene RGBW-Fenster verwerfen):

```cpp
    if (value) broadcastOn(); else broadcastOff();
```

### 4.7 DALI-Ablauf bei RGBW

| Ereignis | DALI |
|---|---|
| Farbe und/oder Helligkeit | temporäre Farbe (`…EB`, `…EC`) + `DAPC` in **einem** Fade; Farbe allein: Einzel-EVG `ACTIVATE`, Gruppe Farbe + Gruppenpegel; Helligkeit allein: Einzel-EVG nur `DAPC`, Gruppe Gruppenfarbe + `DAPC` |
| Farbe an ausgeschalteten Kanal | `ACTIVATE` (Lampe bleibt aus); mit *Ein* bzw. Helligkeit im Fenster ein Befehl |
| Ausschalten, alles 0 | `DAPC 0` |
| Relatives Dimmen | wie `v1dev` (`RECALL MIN`/`UP`/`DOWN`, Abfrage am Ende); offenes Fenster vorher gesendet; vor der Endabfrage die Farbe erneut mit `ACTIVATE` (B25), außer nach Szene oder Broadcast; ein neuer Befehl direkt danach ersetzt Nachsenden und Endabfrage |
| Sperre | wie `v1dev` (Pegel per `DAPC`, Farbe bleibt im Treiber); Farbe aus einem offenen Fenster als temporäre Farbe mit dem Sperrpegel |
| Szene | unverändert `GO TO SCENE` |
| HCL | Einschalten: HCL-Pegel wie *Ein* (Sammelfenster); Nachführung bei brennender Lampe wie *Dimmen absolut*; Farbtemperatur bei RGBW übersprungen |
| Broadcast *Schalten* | nur `DAPC` an `0xFE` |
| *Broadcast Farbe RGBW* | temporäre Farbe an `0xFF` + `DAPC` an `0xFE` |

## 5. Gegenüber dem ersten PR-Stand entfernt oder geändert

Nach dem Review ist der Code auf den aktuellen `v1dev` neu aufgesetzt. Diese Teile des ersten PR-Stands (`838280e`) sind nicht mehr enthalten oder anders gelöst; Einzelheiten im [Testprotokoll, Abschnitt 9](RGBW-Testprotokoll.md#9-überarbeitung-nach-dem-review-rgbw-v2-und-hardwaretest-rp2040esp32).

| Was | Jetzt |
|---|---|
| Eigener RGBW-Zweig in der Sperre (`rgbwLock`, `rgbwUnlock`, `rgbwLockArc`, `rgbwRestoreOnUnlock`), Parameter *Bei Entsperren vorherigen Zustand wiederherstellen*, Speichern während der Sperre | entfernt; RGBW nutzt die gemeinsame Sperre aus `v1dev`. Nachführen beim Entsperren für alle Typen folgt nach Absprache als eigener PR |
| *Broadcast – Zurück* (Modul-Objekt 7, `koHandleBroadcastBack`, `rgbwRestore`, `rgbwSendState`, `rgbwColourKnown`, `isInRgbwGroup`) | entfernt (Vorschlag für alle Typen: Befunde F1) |
| RGBW-Zweig im relativen Dimmen (`loopDimming` am Minimum, `loopStopQuery`, `_stopQueryAt`, Pegelabfrage nach dem Stopp für alle) | entfernt; das neue relative Dimmen aus `v1dev` gilt (Abfrage je Schritt und am Ende, Aus am Minimum). Das Nachsenden der Farbe (B25) ist als Ergänzung an die Endabfrage aus `v1dev` gehängt (`f87a4f7`); es war auf Wunsch im Review entfernt und ist nach dem Test ES6 wieder aufgenommen (Abweichung vom Review, im PR begründet). Seit `306bcdb` nicht mehr nach jedem Dimmen, sondern nur, wenn die Farbe noch gebraucht wird (ES7) |
| `currentState = arc > 0` in `koHandleDimmAbs` (für alle) | entfernt; `v1dev` führt den Merker in `setDimmState` (`syncCurrentState`) |
| RGBW-Behandlung in `setGroupState`, `setSwitchState` nur bei Änderung | entfernt; `v1dev` gibt Schalten und Pegel an die Mitglieder (`setGroupState`/`applyLevel`), RGBW verwirft dort nur das offene Fenster |
| HCL während der Sperre (`v15b`, G24) | entfällt mit dem eigenen Sperrzweig; offen für alle Typen (Befunde G24) |
| Treppenlicht mit RGBW: lief ohne RGBW-Behandlung | Fehlermeldung in der ETS, `isRgbw()` bei Treppenlicht falsch |
| Parameter *Helligkeit bei RGBW* des Einzel-EVG: `%CC%132` | `%CC%140`, weil `%CC%132` in `v1dev` belegt ist |
| Schreibweise „colour“ in Namen, Logtexten und Kommentaren | „color“ wie im Projekt; Bibliotheksnamen (`…COLOUR…`, `DPT_Colour_RGBW`) bleiben |
| Gruppenfarbe nur in der Gruppe | neu: Weitergabe an Mitglieder mit gleichem Farbtyp (Abschnitt 3.1) |

## 6. ETS-Applikation und Speicherlayout

| Thema | Vorher | Nachher |
|---|---|---|
| Farbtyp-Auswahl | HSV, RGB, TW, xyY (2 Bit) | + **RGBW** (3 Bit) |
| Objekte bei RGBW | – | *Farbe RGBW* und *Farbe RGBW Status* (Kanal-Objekte 6/7), DPST-251-600, 6 Byte |
| *Helligkeit bei RGBW* | – | „Über Objekt *Dimmen absolut*“ (Standard) / „Aus dem RGBW-Wert“, nur bei RGBW, mit Hinweistext |
| RGBW + Treppenlicht | – | Fehlermeldung „Diese Konfiguration ist nicht zulässig …“ unter dem Farbtyp |
| Modul-Objekt Broadcast | Schalten, Dimmen absolut | + *Farbe RGBW* (6, DPST-251-600) |
| „Farbe übertragen per“ | sichtbar bei HSV/RGB/xyY | bei RGBW ausgeblendet |
| Szenen-Farbspalte | sichtbar bei HSV, RGB, xyY (Typ 0, 1, 3) | zusätzlich bei RGBW (Typ 4). Derselbe RGB-Farbwähler (3 Byte), **ohne Weiß**; ein Weißfeld je Szene bräuchte rund 1 KB Parameterspeicher (frei sind 63 Byte), gehört zu F4 |
| Kontexthilfe *Farbtyp in Gruppen* (`DGW-Gruppe-Farbtyp`) | – | am Farbtyp der Gruppe und an den 16 Gruppenspalten des Einzel-EVG: nur Mitglieder mit gleichem Farbtyp übernehmen die Gruppenfarbe |
| Reihenfolge der Blöcke (nur Darstellung) | Einzel-EVG: *Treppenlicht*, *Sperre*, *Farbe*; Gruppe: *Farbe*, *Sperre*, *Treppenlicht* | bei beiden *Farbe*, *Treppenlicht*, *Sperre*; kein Einfluss auf Speicher, Objekte oder Firmware |
| Text *Verhalten bei Sperre(n)* (nur Darstellung) | Einzel-EVG „Verhalten bei Sperren“, Gruppe „Verhalten bei Sperre“ | bei beiden „Verhalten bei Sperre“ |
| Tippfehler Gruppe | „Einschalten bei rlativ“ | „Einschalten bei relativ“ |
| Applikationsbeschreibung | Kopf mit Infrarot-Text der Vorlage | Kopf DALI; neuer Abschnitt RGBW (Treiber einrichten, Parameter, Sperre, relatives Dimmen, Treppenlicht) |

`colorType` (*Farbe ansteuern per*) hatte 2 Bit (Werte 0–3, alle vergeben). Für RGBW = 4 braucht er 3 Bit; das Bit dahinter ist belegt, deshalb liegt er jetzt in freien Bits weiter hinten im Parameterblock. Die Blockgröße ändert sich **nicht**. Beim Einzel-EVG nutzt *Helligkeit bei RGBW* eines der frei gewordenen Bits, bei der Gruppe liegt es in Byte 17.

Belegung der betroffenen Bytes (Bitnummer = `BitOffset` der ETS-Vorlage):

**Einzel-EVG, Byte 7**

| Bit | Ausgangscode | Nachher |
|---|---|---|
| 0–1 | *Verhalten bei Sperren* | unverändert (Text jetzt *Verhalten bei Sperre*) |
| 2–3 | *Verhalten bei Entsperren* | unverändert |
| 4 | *Sperren bei* | unverändert |
| 5 | *Farbe ansteuern per* (Teil 1) | **Helligkeit bei RGBW** |
| 6 | *Farbe ansteuern per* (Teil 2) | frei |
| 7 | *Farbe übertragen per* | unverändert |

**Einzel-EVG, Byte 21**

| Bit | Ausgangscode | Nachher |
|---|---|---|
| 0–1 | *Einschalten bei relativ* | unverändert |
| 2 | HCL: *Farbe/Temperatur geändert wird* | unverändert |
| 3 | HCL: *das EVG ausgeschaltet wird* | unverändert |
| 4 | HCL: *der Tag vorbei ist* | unverändert |
| 5–7 | frei | ***Farbe ansteuern per*** (3 Bit) |

**Gruppe, Byte 4**

| Bit | Ausgangscode | Nachher |
|---|---|---|
| 0–1 | *Verhalten bei Entsperren* | unverändert |
| 2–3 | *Farbe ansteuern per* | frei |
| 4 | *HCL aktivieren* | unverändert |
| 5 | *Helligkeit ignorieren (nur xy)* | unverändert |
| 6–7 | HCL-Kurve *Verwende* | unverändert |

**Gruppe, Byte 17**

| Bit | Ausgangscode | Nachher |
|---|---|---|
| 0 | HCL: *das EVG ausgeschaltet wird* | unverändert |
| 1 | HCL: *der Tag vorbei ist* | unverändert |
| 2–4 | frei | ***Farbe ansteuern per*** (3 Bit) |
| 5 | frei | **Helligkeit bei RGBW** |
| 6–7 | frei | frei |

KNX-Speicher laut Build (RP2040, 21.12.2026): **63 Byte frei**, wie im ersten PR-Stand.

## 7. Offen und Abstimmung zur RGBW-Erweiterung

**Offen:**
- Regression der anderen Farbtypen und Kanaltypen: auf Hardware geprüft sind RGB, TW (Tc) und DT6 in den Tests RP2–RP10 und ES1–ES7; HSV und xyY nur aus dem Code.
- Szenen mit Farbe (KNX-Szenen und im Treiber gespeicherte Szenen) mit RGBW. Die Szenenfarbe geht per Konfigurationstransfer nur als RGB, ohne Weiß. Szenen insgesamt überarbeiten: Vorschlag F4 in den [Befunden](RGBW-Befunde-Ausgangscode.md).
- Andere Treiber als der DA4-M: Das Weiß geht mit `SET TEMPORARY WAF DIMLEVEL` (236) an den Treiber (B8). Ob andere RGBW-Treiber das ebenso erwarten oder vorher eine Kanalzuordnung (`SET TEMPORARY RGBWAF CONTROL`, 237) brauchen, ist nicht geprüft.

**Nach dem Review abgestimmt** (nach Absprache):

1. **Speicherplatz des Farbtyps:** zugestimmt (Belegung in Abschnitt 6).
2. **Grundverfahren:** zugestimmt. Farbe und Helligkeit innerhalb von 80 ms gehen als **ein** Befehl an den Treiber (temporäre Farbe + `DAPC`, automatische Aktivierung).
3. **Sperre:** RGBW nutzt die gemeinsame Sperre; das Nachführen beim Entsperren kommt als eigener PR für alle Typen.
4. **Treppenlicht mit RGBW:** nicht zulässig, Fehler in der ETS (Variante b).
5. ***Zurück*:** entfernt.
6. **Gruppenfarbe:** an Mitglieder mit gleichem Farbtyp, ohne Umrechnung.

**Änderungen für alle Kanal- bzw. Farbtypen**

| Stelle | Was sich ändert | Wirkung |
|---|---|---|
| Startwerte `_lastDayValue` / `_lastNightValue` | Statt der Zahlen 100 und 10 (als DALI-Pegel ≈ 1,5 % bzw. 0,1 %) jetzt die Pegel für 100 % bzw. 10 %. | Nur beim ersten Einschalten nach einem Neustart mit *Einschaltwert = 0*, solange noch kein Pegel bekannt ist. |
| `koHandleColorAbs` | *RGB Farbe Status* und *Rot/Grün/Blau Status* werden gesetzt (G28). | Visualisierungen zeigen die Farbe nach *Rot/Grün/Blau absolut*; getestet RP8, ES4. |
| `setDimmState`, `setGroupState`, `loopQueryLevel` | Ein neuer Befehl direkt nach dem relativen Dimmen verwirft die ausstehende Pegelabfrage (G35). | Der Status bleibt nicht mehr auf einem Zwischenwert stehen, z. B. „Ein, 15 %“ bei ausgeschalteter Lampe; getestet ES7b. |
| Gruppenfarbe an die Mitglieder | Mitglieder mit gleichem Farbtyp übernehmen Farbe und Farbstatus der Gruppe; Warnung beim Start bei abweichendem Farbtyp; Kontexthilfe in der ETS. | Status der Einzel-EVGs stimmt nach Gruppenbefehlen; getestet RP6–RP10, ES3–ES5. |
| ETS | Tippfehler „rlativ“, Text *Verhalten bei Sperre*, Reihenfolge der Blöcke. | nur Darstellung |
| `currentColor`, Broadcast *Schalten*, Kommentare | `currentColor` mit 0 initialisiert; Broadcast *Schalten* über `broadcastOn()`/`broadcastOff()`; zwei Kommentare angepasst. | keine sichtbare Wirkung (gleicher `DAPC`) |

Darüber hinaus für alle sichtbar, ohne Verhaltensänderung: das Broadcast-Objekt *Farbe RGBW* (Modul-Objekt 6) in der ETS und die neuen Konsolenbefehle (`getCol`, `aastat`, `aaon`, `aawin`).

## Anhang A: `src/RgbwHelper.h`

```cpp
#pragma once
#include <stdint.h>

/*
 * Helper functions for KNX DPT 251.600 (DPT_Colour_RGBW) and the translation to DALI DT8.
 *
 * Telegram (6 bytes). The field order follows the definition in knx_master.xml (MSB first):
 *   Byte 0: red    (0..255, the ETS shows 0..100 %)
 *   Byte 1: green
 *   Byte 2: blue
 *   Byte 3: white
 *   Byte 4: reserved (0x00)
 *   Byte 5: bits 7..4 reserved, bit 3 = mR, bit 2 = mG, bit 1 = mB, bit 0 = mW  (1 = value valid)
 *
 * Deliberately without dependencies on Arduino or the KNX stack, so that the logic can be tested on a PC
 * (test/test_rgbw_helper.cpp).
 */
namespace RgbwHelper
{
    constexpr uint8_t DataLength = 6;

    constexpr uint8_t ValidRed = 0x08;
    constexpr uint8_t ValidGreen = 0x04;
    constexpr uint8_t ValidBlue = 0x02;
    constexpr uint8_t ValidWhite = 0x01;
    constexpr uint8_t ValidAll = 0x0F;

    /*
     * Takes over only the channels marked as valid in the telegram into color[0..3] (R, G, B, W).
     * Channels that are not marked keep their previous value.
     * Returns the validity mask (lower 4 bits). 0 = the telegram changes nothing.
     */
    inline uint8_t decode(const uint8_t *data, uint8_t *color)
    {
        const uint8_t valid = data[5] & ValidAll;
        if (valid & ValidRed)
            color[0] = data[0];
        if (valid & ValidGreen)
            color[1] = data[1];
        if (valid & ValidBlue)
            color[2] = data[2];
        if (valid & ValidWhite)
            color[3] = data[3];
        return valid;
    }

    /*
     * true if all four channels (R, G, B, W) are 0. This counts as "off".
     */
    inline bool isOff(const uint8_t *color)
    {
        return color[0] == 0 && color[1] == 0 && color[2] == 0 && color[3] == 0;
    }

    /*
     * Writes color[0..3] as a 6-byte telegram (e.g. for the status object). All channels are marked as valid.
     */
    inline void encode(const uint8_t *color, uint8_t *data)
    {
        data[0] = color[0];
        data[1] = color[1];
        data[2] = color[2];
        data[3] = color[3];
        data[4] = 0x00;
        data[5] = ValidAll;
    }

    /*
     * DALI level: for DT8, 255 means "MASK" (= do not change this channel), 254 is the maximum.
     */
    inline uint8_t daliLevel(uint8_t value)
    {
        return value == 255 ? 254 : value;
    }

    /*
     * Reverse of daliLevel(): DALI level (254 = maximum) -> KNX value (255 = 100 %).
     */
    inline uint8_t knxFromDaliLevel(uint8_t level)
    {
        return level == 254 ? 255 : level;
    }

    /*
     * Color from the four report values (R, G, B, W) of the driver (QUERY_COLOUR_VALUE, selectors 233-236).
     * Usable only if no value is 255 (MASK = unknown) and at least one channel is lit: a driver that reports
     * only zeros has no color (yet), and a color of all zeros would be "off".
     * Returns true and writes color[0..3] if the color can be taken over. Currently used only by the host test,
     * kept for a later color query of the driver.
     */
    inline bool colorFromDriver(const uint8_t *report, uint8_t *color)
    {
        for (uint8_t i = 0; i < 4; i++)
            if (report[i] == 255)
                return false;
        if (report[0] == 0 && report[1] == 0 && report[2] == 0 && report[3] == 0)
            return false;
        for (uint8_t i = 0; i < 4; i++)
            color[i] = knxFromDaliLevel(report[i]);
        return true;
    }

    /*
     * Brightness from the RGBW value ("slider" mode): the largest channel is the brightness (255 = 100 %), the ratio
     * of the channels to each other is the color mix. The DA4-M ignores the amplitude of color values (it
     * normalises), so the brightness has to be sent as an own level.
     */
    inline uint8_t maxChannel(const uint8_t *color)
    {
        uint8_t m = color[0];
        for (uint8_t i = 1; i < 4; i++)
            if (color[i] > m)
                m = color[i];
        return m;
    }

    /*
     * Color mix: color scaled so that the largest channel is 255 (all 0 stays 0).
     */
    inline void normalise(const uint8_t *color, uint8_t *mix)
    {
        const uint8_t m = maxChannel(color);
        for (uint8_t i = 0; i < 4; i++)
            mix[i] = m == 0 ? 0 : (uint8_t)(((uint16_t)color[i] * 255 + m / 2) / m);
    }

    /*
     * Reverse: scale the color mix (largest channel 255) to the amplitude amp (= largest channel).
     */
    inline void scale(const uint8_t *mix, uint8_t amp, uint8_t *color)
    {
        for (uint8_t i = 0; i < 4; i++)
            color[i] = (uint8_t)(((uint16_t)mix[i] * amp + 127) / 255);
    }

    // Amplitude (0..255) <-> brightness in percent (0..100, linear)
    inline float percentFromAmplitude(uint8_t amp)
    {
        return amp * 100.0f / 255.0f;
    }

    inline uint8_t amplitudeFromPercent(float percent)
    {
        if (percent <= 0.0f)
            return 0;
        if (percent >= 100.0f)
            return 255;
        return (uint8_t)(percent * 2.55f + 0.5f);
    }
}
```

## Anhang B: vollständiges Diff

Erzeugt mit `git diff 493201d rgbw-v2 -- src test doc/Applikationsbeschreibung-Dali.md` (Stand `6ee8b33`).

```diff
diff --git a/doc/Applikationsbeschreibung-Dali.md b/doc/Applikationsbeschreibung-Dali.md
index 5f9374e..d9bfae0 100644
--- a/doc/Applikationsbeschreibung-Dali.md
+++ b/doc/Applikationsbeschreibung-Dali.md
@@ -1,36 +1,14 @@
-# **Infrarot**
+# **DALI-Gateway**
 
 <!-- DOC HelpContext="Dokumentation" -->
 
 <!-- DOCCONTENT
-Eine vollständige Applikationsbeschreibung ist unter folgendem Link verfügbar: https://github.com/openknx/OFM-Infrared/blob/v1/doc/Applikationsbeschreibung-Infrarot.md
+Eine vollständige Applikationsbeschreibung ist unter folgendem Link verfügbar: https://github.com/OpenKNX/OFM-Dali/blob/v1dev/doc/Applikationsbeschreibung-Dali.md
 DOCCONTENT -->
 
-Das Modul ermöglicht das Senden und Empfangen von IR-Codes.
+Das Modul steuert DALI-Treiber über KNX: Einzeladressen, Gruppen und Broadcast, mit Schalten, Dimmen, Farbe, HCL, Sperre und Szenen.
 <!-- DOCEND -->
 
-## **Allgemein**
-
-Auf dieser Seite sieht man die in der Applikation verwendete Modulversion und die Anzahl der IR-Codes, die der Benutzer verwenden möchte.
-
-### **Verfügbare Kanäle**
-
-Um die Applikation übersichtlicher zu gestalten, kann hier ausgewählt werden, wie viele Kanäle in der Applikation verfügbar und editierbar sind. Die Maximalanzahl der Kanäle hängt von der Firmware des Gerätes ab, dass dieses Modul verwendet.
-
-Die ETS ist auch schneller in der Anzeige, wenn sie weniger (leere) Kanäle darstellen muss. Insofern macht es Sinn, nur so viele Kanäle anzuzeigen, wie man wirklich braucht.
-
-## **Tasen**
-
-<!-- DOC -->
-### **Modus**
-
-Hier wählst du ob einen IR-Code einer Fernbediunung empfangen möchtest um etwas zu schalten oder aber ob du einen IR-Code senden möchtest.
-
-<!-- DOC HelpContext="Code" -->
-### **IR-Code**
-
-Der IR-Code sind die Rohdaten zum Senden oder Emfpangen. Der zuletzt empfange IR-Code kann über den Button "Auslesen" direkt vom Gerät gelesen werden. Über "Senden" kann dieser Code auch testweise gesendet werden.
-
 # Nach Geräten suchen
 
 
@@ -56,4 +34,78 @@ Sie sind dann nicht mehr einzeln ansprechbar.
 ### Kurzadressen setzen
 
 Ist diese Option aktiviert, werden alle EVGs ohne eine Kurzadresse, eine freie Kurzadresse zugewiesen.  
-Diese Funktion füllt lücken von unten nach oben auf.  
\ No newline at end of file
+Diese Funktion füllt lücken von unten nach oben auf.  
+# RGBW
+
+Für DT8-Treiber mit vier Kanälen (Rot, Grün, Blau, Weiß) gibt es bei Einzeladressen und Gruppen den Farbtyp **RGBW**. Die Farbe kommt über ein 6-Byte-Objekt (DPT 251.600), die Helligkeit wie gewohnt über *Schalten*, *Dimmen absolut* und *Dimmen relativ*. Farbe und Helligkeit, die kurz nacheinander eintreffen, gehen als **ein** DALI-Befehl an den Treiber und blenden gemeinsam in einem Fade (einem weichen Übergang, dessen Dauer die Fade-Zeit des Treibers bestimmt).
+
+Voraussetzung ist, dass der Treiber die DT8-Funktion „automatische Aktivierung“ beherrscht und sie eingeschaltet ist (ab Werk üblich). Dabei merkt sich der Treiber eine gesendete Farbe zunächst nur vor und übernimmt sie mit dem nächsten Helligkeitsbefehl, sodass Farbe und Helligkeit gemeinsam überblenden. Getestet wurde mit dem DA4-M im RGBW-Modus.
+
+## **Treiber einrichten**
+
+Beim Treiber im Reiter *DALI Einstellungen* die Gruppen anhaken und übertragen. Für RGBW empfiehlt sich *Power On Level* und *Failure On Level* = **Inaktiv**: Dann kommt der Treiber nach einem Ausfall seiner Versorgung mit dem letzten Pegel und der letzten Farbe zurück und bleibt bei einem Ausfall des DALI-Busses unverändert. Mit dem Werkswert (100 %) leuchtet er danach voll weiß.
+
+## **Einzeladresse und Gruppe**
+
+### **Farbe ansteuern per**
+
+Mit **RGBW** werden die Objekte *Farbe RGBW* und *Farbe RGBW Status* eingeblendet. Bei Einzeladressen muss der *Gerätetyp* „DT8 – Farbe“ sein, bei Gruppen „Farbig“.
+
+### **Helligkeit bei RGBW**
+
+Legt fest, woher die Helligkeit kommt.
+
+**Über Objekt „Dimmen absolut“ (Farbe = nur Mischung):** Die Farbe bestimmt nur das Verhältnis der Kanäle zueinander, die Helligkeit kommt über *Schalten*, *Dimmen absolut* und *Dimmen relativ*. Richtig für Visualisierungen mit eigener Helligkeitsadresse.
+
+**Aus dem RGBW-Wert (größter Kanal = Helligkeit):** Der größte Kanal des RGBW-Werts ist die Helligkeit, eine Farbe größer 0 schaltet ein, eine Farbe aus lauter Nullen schaltet aus. Für Visualisierungen, die nur ein Farbobjekt senden. *Dimmen absolut* bleibt nutzbar, der Status von *Farbe RGBW* folgt dann der Helligkeit.
+
+### **Weitere Parameter bei RGBW**
+
+* *Einschaltwert Tag / Nacht*: Helligkeit beim Einschalten, wenn keine HCL-Helligkeit aktiv ist. 0 = letzter Dimmwert.
+* *Verhalten bei Sperre / Entsperren*: wie bei den anderen Kanaltypen; bei RGBW wirkt die Sperre nur auf die Helligkeit, die Farbe bleibt im Treiber. Eine Farbe, die kurz vor dem Sperrbefehl eintrifft (noch im Sammelfenster), wird wie bei anderen Kanaltypen noch ausgeführt; mit einem Sperrwert zusammen in einem Fade.
+* *Dimmen relativ*: wie bei den anderen Kanaltypen. Kommt das Dimmen kurz nach einer Farbe (z. B. Taster direkt nach dem Farbwechsel), dimmt die Lampe zunächst in der bisherigen Farbe; die neue Farbe blendet nach dem Loslassen ein, weil der Treiber einen Farbwechsel während des Dimmens abbricht.
+* *Betriebsart*: Treppenlicht ist mit RGBW nicht zulässig, die ETS zeigt dann einen Fehler.
+* *HCL aktivieren*: Die HCL-Helligkeit wird bei RGBW verwendet, eine aktivierte Farbtemperatur wird übersprungen.
+* *Farbe übertragen per*: ohne Bedeutung bei RGBW.
+
+## **Kommunikationsobjekte**
+
+| Objekt | DPT | Richtung | Beschreibung |
+|---|---|---|---|
+| Farbe RGBW | 251.600 | Eingang | Rot, Grün, Blau, Weiß (je 0–100 %) mit Gültigkeitsbits. Bei Einzeladressen bleiben Kanäle ohne Gültigkeitsbit unverändert, Gruppen bekommen immer die vollständige Farbe (Kanäle ohne Gültigkeitsbit = 0). |
+| Farbe RGBW Status | 251.600 | Ausgang | zuletzt gesendete Farbe |
+| Dali: Broadcast – Farbe RGBW | 251.600 | Eingang | Farbe an alle RGBW-Treiber, Helligkeit (größter Kanal) an alle Treiber; alles 0 = aus. Die Kanäle und Gruppen behalten ihren gespeicherten Zustand, es wird kein Status gesendet. |
+
+## **Verhalten**
+
+* **Einschalten** (*Schalten* Ein, *Dimmen absolut* > 0): gespeicherte Farbe und Helligkeit in einem Fade.
+* **Ausschalten** (*Schalten* Aus, *Dimmen absolut* 0): Helligkeit 0, die Farbe bleibt in Gateway und Treiber gespeichert.
+* **Farbe an einen ausgeschalteten Kanal:** Die Farbe wird im Treiber gesetzt, die Lampe bleibt aus. Beim nächsten Einschalten kommt sie in dieser Farbe.
+* **Farbe allein bei brennender Lampe:** Einzeladresse: nur die Farbe, die Helligkeit bleibt. Gruppe: Farbe mit der gespeicherten Gruppenhelligkeit, damit alle Treiber der Gruppe denselben Zustand haben.
+* **Helligkeit allein bei brennender Lampe:** Einzeladresse: nur die Helligkeit, die Farbe bleibt. Gruppe: Helligkeit mit der gespeicherten Gruppenfarbe.
+* **Farbe an eine Gruppe:** Die Einzel-EVGs der Gruppe mit demselben Farbtyp übernehmen die Farbe (gespeicherte Farbe und *Farbe RGBW Status*), wie beim Pegel. EVGs mit anderem Farbtyp werden nicht nachgeführt; das Gateway meldet sie beim Start im Log. Das gilt für alle Farbtypen.
+* **Farbe und Helligkeit innerhalb von 80 ms:** ein Befehl, ein Fade. Das Gateway wartet nach dem ersten Telegramm diese Zeit (Sammelfenster, einstellbar mit `aawin`) auf das zweite. Zwei Befehle mit größerem Abstand können sich gegenseitig den Fade abbrechen, weil der Treiber nur einen Fade gleichzeitig ausführt.
+* **Dimmen relativ:** wie bei den anderen Kanaltypen, die Farbe bleibt unverändert.
+* **Broadcast Schalten / Dimmen:** nur Helligkeit an alle Treiber, jede RGBW-Leuchte in der Farbe aus ihrem Treiber.
+* **HCL:** Beim Einschalten und, wenn *HCL anwenden* = „Auch wenn eingeschaltet ist“, bei brennender Lampe kommt die HCL-Helligkeit zusammen mit der Farbe.
+* **Szenen:** unverändert, der Treiber fährt seine gespeicherten Werte an. Die Statusobjekte werden danach nicht nachgeführt.
+* **Nach einem Neustart des Gateways** ist die Farbe bis zum ersten Farbtelegramm unbekannt, beim Einschalten geht bis dahin nur die Helligkeit.
+
+## **Welche Helligkeit gilt?**
+
+1. Die zuletzt zugeschickte Helligkeit (*Dimmen absolut*, *Dimmen relativ*, nach einem Neustart die aus dem Treiber gelesene, im HCL-Automatikmodus die HCL-Nachführung).
+2. Die HCL-Helligkeit, wenn HCL aktiv ist und im Automatikmodus steht: beim Einschalten und wenn keine letzte Helligkeit bekannt ist.
+3. Der *Einschaltwert Tag / Nacht*; steht er auf 0, die letzte Helligkeit.
+
+*Min* und *Max* gelten als Grenzen für alle Werte.
+
+## **Konsolenbefehle**
+
+| Befehl | Funktion |
+|---|---|
+| `getCol yy [sel]` | fragt Farbmerkmale, Farbstatus und Farbwerte des Treibers `yy` ab, ändert nichts |
+| `aastat` | zeigt für alle RGBW-Kanäle, ob die automatische Aktivierung im Treiber eingeschaltet ist |
+| `aaon [yy]` | schaltet die automatische Aktivierung dauerhaft im Treiber ein (ohne `yy` bei allen RGBW-Kanälen) |
+| `aawin nnn` | Sammelfenster in ms (0–1000, Standard 80, 0 = sofort senden), gilt bis zum Neustart |
+
+Kommen Farbe und Helligkeit nicht in einem Fade, zuerst mit `aastat` prüfen und bei *OFF* mit `aaon` einschalten.
diff --git a/src/Baggages/Help_de/DGW-Gruppe-Farbtyp.md b/src/Baggages/Help_de/DGW-Gruppe-Farbtyp.md
new file mode 100644
index 0000000..516c2a2
--- /dev/null
+++ b/src/Baggages/Help_de/DGW-Gruppe-Farbtyp.md
@@ -0,0 +1,9 @@
+﻿### Farbtyp in Gruppen
+
+Alle EVGs einer Gruppe sollten denselben Farbtyp haben wie die Gruppe (z. B. alle RGBW).
+
+Ein Farbbefehl an die Gruppe geht per DALI an alle EVGs der Gruppe. Das Gateway führt danach die gespeicherte Farbe und den Farbstatus der einzelnen EVGs nach, aber nur bei EVGs mit demselben Farbtyp wie die Gruppe. Es wird nicht umgerechnet.
+
+Bei EVGs mit anderem Farbtyp bleiben die gespeicherte Farbe und der Farbstatus auf dem alten Wert. Wird ein solches EVG später einzeln eingeschaltet, kommt es in seiner eigenen, zuletzt gespeicherten Farbe.
+
+Das Gateway meldet solche EVGs beim Start im Log.
diff --git a/src/DaliChannel.cpp b/src/DaliChannel.cpp
index d041d9c..59fdc80 100644
--- a/src/DaliChannel.cpp
+++ b/src/DaliChannel.cpp
@@ -1,4 +1,5 @@
 #include "DaliChannel.h"
+#include "RgbwHelper.h"
 #include "OpenKNX.h"
 
 DaliChannel::DaliChannel(Dali::Master &_daliMaster) : daliMaster(_daliMaster) {}
@@ -109,6 +110,186 @@ void DaliChannel::loop1()
     loopDimming();
     loopError();
     loopQueryLevel();
+    loopRgbwWindow();
+}
+
+// ---------------------------------------------------------------------------------------------------------
+// RGBW control (behaviour for the user: doc/Applikationsbeschreibung-Dali.md, section RGBW):
+// The driver has ONE fade engine (tested with the DA4-M): every new fade command (DAPC, ACTIVATE, UP/DOWN) aborts
+// the running fade and the driver stays where it is. RGBW follows the RGB code (every telegram = one DALI command =
+// one fade, no bus query, no waiting for the end of a fade, no time marks) with these deviations:
+// 1. Collection window (rgbwWindowMs, default 80 ms): every RGBW command goes through it. Telegrams that arrive close
+//    together (Home Assistant sends color and brightness ~20 ms apart) become ONE command: the color as temporary
+//    value (SET TEMPORARY RGB/WAF, no ACTIVATE) and the DAPC right behind it; the DAPC activates the color
+//    ("automatic activation"), color and level fade together.
+// 2. Switch-on (Schalten Ein, Dimmen absolut > 0) always sends the stored color as temporary value with the DAPC.
+//    Without a known color only the DAPC goes out (like RGB).
+// 3. Group = standard: a group command always carries both targets (temporary color + DAPC), also a color alone
+//    (with the stored group level) or a level alone (with the stored group color). All members return to the
+//    state of the group.
+// 4. Single channel = exception: a color alone on a lit channel goes out with ACTIVATE, a level alone as DAPC.
+//    Sent separately (outside the window), the second command may abort the fade of the first one (accepted).
+// 5. A color for a switched-off channel goes out with ACTIVATE (after the window), the lamp stays off. Exception:
+//    brightness from the RGBW value (slider mode), there a color > 0 switches on.
+// 6. Broadcast: level only (module). Broadcast RGBW: own value, the channels keep their state.
+// 7. Lock: common lock of all channel types (level only, the driver keeps its color); a pending window is executed
+//    first, like a command that reached a DT6 channel before the lock (with a lock level: one fade with it).
+// 8. Staircase: not available with RGBW (ETS shows an error), isRgbw() is false for a staircase channel.
+// 9. Relative dimming: the first UP/DOWN aborts a color fade that is still running (also a pending window that is
+//    sent at the start of dimming) and does not take over the temporary color. After the relative dimming the
+//    stored color is sent again with ACTIVATE, right before the final level query (loopDimming), but only if
+//    - a color was sent since the last scene, broadcast or off (otherwise the lamp keeps e.g. the scene color), and
+//    - no other command follows the dimming (its fade would be cut off); a level or lock level takes the color along.
+// 10. The members of a group follow the group color whenever it is sent, also with a level command (see 3).
+// ---------------------------------------------------------------------------------------------------------
+bool DaliChannel::isRgbw()
+{
+    // RGBW and staircase are not allowed together (ETS error); a staircase channel runs without the RGBW logic
+    return !_isStaircase && (_isGroup ? ParamDGWG_colorType : ParamDGW_colorType) == PT_colorType_RGBW;
+}
+
+// Level request (Schalten Ein, Dimmen absolut > 0, level from the color value in slider mode). arc > 0.
+// Call it BEFORE currentState is set by the caller: a request on a switched-off channel always takes the color.
+void DaliChannel::rgbwRequestLevel(uint8_t arc)
+{
+    if (!currentState)
+        _winFromOff = true;
+    _winLevel = arc;
+    rgbwStartWindow();
+}
+
+// Color request of a lit channel (the color is already stored in currentColor / _mix)
+void DaliChannel::rgbwRequestColor()
+{
+    _winColor = true;
+    rgbwStartWindow();
+}
+
+void DaliChannel::rgbwStartWindow()
+{
+    if (rgbwWindowMs == 0)
+    {
+        rgbwFlush();
+        return;
+    }
+    if (_winPending)
+        return; // the window keeps running, the newest values are sent at its end
+    _winPending = true;
+    _winAt = millis() + rgbwWindowMs;
+}
+
+void DaliChannel::loopRgbwWindow()
+{
+    if (_winPending && (long)(millis() - _winAt) >= 0)
+        rgbwFlush();
+}
+
+// End of the collection window: send what was requested, as one command where possible
+void DaliChannel::rgbwFlush()
+{
+    _winPending = false;
+    const bool colorKnown = !RgbwHelper::isOff(currentColor);
+    const bool dimming = _dimmDirection != DimmDirection::None;
+    if (!dimming && _dimmColorPending)
+    {
+        // command right after relative dimming: the color that is still to be sent again goes with it
+        _dimmColorPending = false;
+        _winColor = true;
+    }
+    bool colorSent = false;
+
+    if (_winLevel > 0)
+    {
+        if (colorKnown && (_winFromOff || _winColor || _isGroup))
+        {
+            // switch-on, color + level in the window, or a group (always both targets): one fade
+            sendColor(false); // temporary color, activated by the DAPC
+            colorSent = true;
+            daliMaster.sendArc(_channelIndex, _winLevel, _isGroup);
+            logDebugP("RGBW: level %i with temporary color (one fade)", _winLevel);
+        }
+        else
+        {
+            // single channel, level alone on a lit channel (like RGB)
+            daliMaster.sendArc(_channelIndex, _winLevel, _isGroup);
+            logDebugP("RGBW: level %i", _winLevel);
+        }
+    }
+    else if (_winColor && colorKnown)
+    {
+        colorSent = true;
+        if (!currentState)
+        {
+            // switched-off channel or group: the color fades in unseen at level 0, the lamp stays off
+            sendColor(true);
+            logDebugP("RGBW: color for a switched-off channel, lamp stays off (ACTIVATE)");
+        }
+        else if (_isGroup)
+        {
+            // group: color alone with the stored group level, one fade, all members to the group state
+            uint8_t level = rgbwStoredLevel();
+            sendColor(false);
+            daliMaster.sendArc(_channelIndex, level, _isGroup);
+            logDebugP("RGBW: group color with the group level %i (one fade)", level);
+        }
+        else
+        {
+            // single channel, color alone on a lit channel (like RGB)
+            sendColor(true);
+            logDebugP("RGBW: color (ACTIVATE)");
+        }
+    }
+
+    if (colorSent)
+    {
+        _colorSent = true;
+        if (dimming)
+            _dimmColorPending = true; // the next UP/DOWN cuts it off
+        sendColorToMembers(); // group: all members now have the group color, also after a level command
+    }
+
+    _winLevel = 0;
+    _winColor = false;
+    _winFromOff = false;
+}
+
+// Drops a pending window (scene, group or broadcast command, off), also a color to be sent again after dimming
+void DaliChannel::rgbwCancel()
+{
+    _colorSent = false;
+    _dimmColorPending = false;
+    _winPending = false;
+    _winLevel = 0;
+    _winColor = false;
+    _winFromOff = false;
+}
+
+// Plain level off; the color stays stored in gateway and driver
+void DaliChannel::rgbwOff()
+{
+    rgbwCancel();
+    currentState = false;
+    logDebugP("RGBW: off");
+    daliMaster.sendArc(_channelIndex, 0x00, _isGroup);
+}
+
+// Stored level of a lit channel or group (DALI arc value): the last level, otherwise the switch-on value
+uint8_t DaliChannel::rgbwStoredLevel()
+{
+    if (currentStep > 0)
+        return currentStep;
+    return rgbwOnValue();
+}
+
+// Switch-on value: the HCL brightness (HCL active, auto mode) before the day/night value (0 = last value)
+uint8_t DaliChannel::rgbwOnValue()
+{
+    if (useHclBrightness())
+        return DaliHelper::percentToArc(_hclCurrentBri);
+    uint8_t onValue = isNight ? _onNight : _onDay;
+    if (onValue == 0)
+        onValue = isNight ? _lastNightValue : _lastDayValue;
+    return onValue;
 }
 
 void DaliChannel::loopStaircase()
@@ -134,6 +315,17 @@ void DaliChannel::loopDimming()
         if (_dimmFinalQuery && _queryId == 0 && millis() - _dimmLast > DimmInterval)
         {
             _dimmFinalQuery = false;
+            // RGBW: UP/DOWN cut off a color fade that was still running, send the color again (concept point 9)
+            // With an open collection window the color goes out with that command instead (rgbwFlush)
+            if (_dimmColorPending && !_winPending)
+            {
+                _dimmColorPending = false;
+                if (isRgbw() && !RgbwHelper::isOff(currentColor))
+                {
+                    sendColor(true);
+                    sendColorToMembers();
+                }
+            }
             queryActualLevel();
         }
         return;
@@ -305,7 +497,7 @@ void DaliChannel::loopError()
 
 void DaliChannel::loopQueryLevel()
 {
-    if(_queryInterval > 0 && _queryId == 0 && (millis() - _lastValueQuery) > (_queryInterval*1000))
+    if(_queryInterval > 0 && _queryId == 0 && !_dimmFinalQuery && (millis() - _lastValueQuery) > (_queryInterval*1000))
     {
         logDebugP("Query actual level");
         _lastValueQuery = millis();
@@ -396,8 +588,8 @@ void DaliChannel::processInputKo(GroupObject &ko)
         //logDebugP("Got SHORT KO %i", chanIndex);
     }
 
-    // Case numbers not listed below (1, 4, 7, 10, 13, 16, 19) are read-only
-    // *_state KOs and are never received as input here.
+    // Case numbers not listed below (1, 4, 7, 10, 13, 16, 19) are the *_state KOs; they are handed to us
+    // when we write them ourselves and are ignored here.
     switch (chanIndex)
     {
     case DGW_Koswitch:
@@ -475,6 +667,15 @@ void DaliChannel::koHandleScene(GroupObject &ko)
         return;
     }
 
+    // the driver executes the scene on its own: a pending RGBW window and the level target are dropped
+    if (isRgbw())
+    {
+        rgbwCancel();
+        if (_isGroup && _members != nullptr)
+            for (int i = 0; i < ChannelCount; i++)
+                if ((_members[i]._groups & (1 << _channelIndex)) && _members[i].isRgbw())
+                    _members[i].rgbwCancel();
+    }
     daliMaster.sendCommand(_channelIndex, Dali::Command::GO_TO_SCENE | number, _isGroup);
 }
 
@@ -537,8 +738,18 @@ void DaliChannel::koHandleColorAbs(GroupObject &ko, ColorChannel channel)
     logDebugP("AutoSwitchConfig %i %i", ParamDGW_hcl_manu_col, _hclIsAutoMode);
 
     currentColor[(uint8_t)channel] = ko.value(Dpt(5, 4));
+
+    // status objects as with "RGB Farbe" (handleColorRGB / handleColorHSV): combined value and single channels,
+    // so the members of a group can follow them (sendColorToMembers)
+    uint32_t value = ((uint32_t)currentColor[0] << 16) | ((uint32_t)currentColor[1] << 8) | currentColor[2];
+    sendKoStateOnChange(DGW_Kocolor_rgb_state, value, Dpt(232, 600));
+    sendKoStateOnChange(DGW_Kocolor_red_state, currentColor[0], Dpt(5, 4));
+    sendKoStateOnChange(DGW_Kocolor_green_state, currentColor[1], Dpt(5, 4));
+    sendKoStateOnChange(DGW_Kocolor_blue_state, currentColor[2], Dpt(5, 4));
+
     updateCurrentDimmValue();
     sendColor();
+    sendColorToMembers();
     logDebugP("AutoSwitchConfig2 %i %i", ParamDGW_hcl_manu_col, _hclIsAutoMode);
 }
 
@@ -573,7 +784,10 @@ void DaliChannel::handleSwitchNormal(GroupObject &ko)
         } else {
             logDebugP(isNight ? "Turning on night value" : "Turning on day value");
         }
-        daliMaster.sendArc(_channelIndex, onValue, _isGroup);
+        if (isRgbw())
+            rgbwRequestLevel(onValue); // collection window, then (temporary color +) DAPC
+        else
+            daliMaster.sendArc(_channelIndex, onValue, _isGroup);
 
         if(useHclTemperature())
         {
@@ -586,7 +800,10 @@ void DaliChannel::handleSwitchNormal(GroupObject &ko)
     else
     {
         logDebugP("Turning off");
-        daliMaster.sendArc(_channelIndex, 0x00, _isGroup);
+        if (isRgbw())
+            rgbwOff();
+        else
+            daliMaster.sendArc(_channelIndex, 0x00, _isGroup);
         setSwitchState(false);
     }
 }
@@ -602,7 +819,7 @@ bool DaliChannel::useHclBrightness()
 
 bool DaliChannel::useHclTemperature()
 {
-    // 0 = no HCL value received yet, keep the current colour temperature
+    // 0 = no HCL value received yet, keep the current color temperature
     if(_hclCurve == HclDisabled || !_hclIsAutoMode || _hclCurrentTemp == 0)
         return false;
     uint8_t _channelIndex = _hclCurve; // ParamDGWH_* are indexed by the curve
@@ -684,6 +901,14 @@ void DaliChannel::koHandleDimmRel(GroupObject &ko)
         return;
     }
 
+    if (isRgbw())
+    {
+        // a pending window goes out first
+        if (_winPending)
+            rgbwFlush();
+        _dimmColorPending = _colorSent; // send the color again after dimming (concept point 9)
+    }
+
     currentDimmValue = &currentStep;
     currentDimmType = DimmType::Brigthness;
     _dimmLastStatus = millis();
@@ -707,6 +932,8 @@ void DaliChannel::koHandleDimmRel(GroupObject &ko)
                 daliMaster.sendCommand(_channelIndex, Dali::Command::RECALL_MIN, _isGroup, true);
                 *currentDimmValue = _min;
                 currentState = true;
+                if (isRgbw())
+                    setSwitchState(true, false); // RGBW: "on" right away (the original code reports it only at the stop)
                 queryActualLevel();
                 logDebugP("starting with min %i", _min);
                 _dimmLast = millis();
@@ -737,10 +964,44 @@ void DaliChannel::koHandleDimmAbs(GroupObject &ko)
     float value = DaliHelper::dpt5ToPercent(raw);
     uint8_t arc = DaliHelper::percentToArc(value);
     logDebugP("Dimming absolute to %.2f%% (arc %i)", value, arc);
-    daliMaster.sendArc(_channelIndex, arc, _isGroup);
+    if (isRgbw())
+    {
+        if (arc == 0)
+            rgbwOff();
+        else
+            rgbwRequestLevel(arc); // collection window, then (temporary color +) DAPC
+    }
+    else
+        daliMaster.sendArc(_channelIndex, arc, _isGroup);
     setDimmState(arc, true, true);
 }
 
+bool DaliChannel::rgbwSliderMode()
+{
+    return isRgbw() && (_isGroup ? ParamDGWG_rgbwBri : ParamDGW_rgbwBri) == PT_rgbwBri_color;
+}
+
+// DALI arc value that belongs to the amplitude (largest channel) of the stored color
+uint8_t DaliChannel::rgbwArcFromColor()
+{
+    return DaliHelper::percentToArc(RgbwHelper::percentFromAmplitude(RgbwHelper::maxChannel(currentColor)));
+}
+
+// Slider mode: the level changed (absolute / relative dimming, switch on, query of the driver). The color status
+// follows as mix x level, so that a client that reads the brightness from the color value sees it.
+void DaliChannel::rgbwSliderStatus(uint8_t arc)
+{
+    if (arc == 0 || !rgbwSliderMode() || RgbwHelper::isOff(_mix) || RgbwHelper::isOff(currentColor))
+        return;
+    if (rgbwArcFromColor() == arc)
+        return; // the color value already stands for this level (e.g. it just came in)
+    uint8_t amp = RgbwHelper::amplitudeFromPercent(DaliHelper::arcToPercentFloat(arc));
+    if (amp == 0)
+        amp = 1;
+    RgbwHelper::scale(_mix, amp, currentColor);
+    sendRgbwState();
+}
+
 void DaliChannel::koHandleLock(GroupObject &ko)
 {
     bool value = ko.value(Dpt(1, 1));
@@ -779,6 +1040,26 @@ void DaliChannel::koHandleLock(GroupObject &ko)
         percent = _isGroup ? ParamDGWG_unlockvalue : ParamDGW_unlockvalue;
     }
 
+    // RGBW: a pending collection window holds telegrams that arrived before the lock / unlock command. They are
+    // executed, like on a DT6 channel, so color and status stay consistent with the driver. The same applies to a
+    // color that is still to be sent again after relative dimming.
+    if (isRgbw() && (_winPending || _dimmColorPending))
+    {
+        if (behave != PT_lock_no && (_winColor || _dimmColorPending) && !RgbwHelper::isOff(currentColor))
+        {
+            // the lock behaviour sends a level next: the color goes as temporary color and is activated by that DAPC
+            // (one fade). A separate ACTIVATE would be cut off by the DAPC that follows directly.
+            sendColor(false);
+            rgbwCancel();
+            _colorSent = true;
+            sendColorToMembers();
+        }
+        else if (_winPending)
+        {
+            rgbwFlush();
+        }
+    }
+
     uint8_t arc = 0;
     switch (behave)
     {
@@ -842,11 +1123,18 @@ void DaliChannel::koHandleColor(GroupObject &ko)
         case PT_colorType_XYY:
             handleColorXYY(ko);
             break;
+
+        case PT_colorType_RGBW:
+            // switching and status objects are handled there; the members follow only a color (not "all 0 = off")
+            if (handleColorRGBW(ko))
+                sendColorToMembers();
+            return;
     }
+    sendColorToMembers();
 
     if(!currentState)
         setDimmState(_onDay, true, true); // TODO get real
-    
+
     logDebugP("AutoConf %i %i %i", _isGroup, _isGroup ? ParamDGW_hcl_manu_col : ParamDGWG_hcl_manu_col, _hclIsAutoMode);
 }
 
@@ -884,6 +1172,92 @@ void DaliChannel::handleColorRGB(GroupObject &ko)
     sendColor();
 }
 
+// returns true when a color was taken (false: wrong size, no valid channel, all 0 = off)
+bool DaliChannel::handleColorRGBW(GroupObject &ko)
+{
+    // DPT 251.600 has 6 bytes: R, G, B, W, reserved, validity bits (mR, mG, mB, mW)
+    if (ko.valueSize() != RgbwHelper::DataLength)
+    {
+        logErrorP("RGBW: unexpected object size %i", (int)ko.valueSize());
+        return false;
+    }
+
+    // Decode into a copy first: all channels 0 means "off" and must not overwrite the stored color.
+    // A single channel keeps the channels that are not marked valid (the color of the driver is known). A group
+    // always takes a complete color: its members can also belong to other groups or be changed on their own, so
+    // the color stored in the group is not reliable. The channels that are not marked valid are 0 there.
+    uint8_t newColor[4] = {0, 0, 0, 0};
+    if (!_isGroup)
+        memcpy(newColor, currentColor, sizeof(newColor));
+    const uint8_t valid = RgbwHelper::decode(ko.valueRef(), newColor);
+    if (valid == 0)
+    {
+        logDebugP("RGBW: no valid channel in telegram, ignored");
+        return false;
+    }
+
+    logDebugP("Got RGBW: %i %i %i %i (valid %X)%s", newColor[0], newColor[1], newColor[2], newColor[3], valid, _isGroup && valid != 0x0F ? " group: channels that are not valid are 0" : "");
+
+    if (RgbwHelper::isOff(newColor))
+    {
+        // R = G = B = W = 0 -> switch the channel off (status objects report "Off", 0 %).
+        // The last color stays stored in gateway and driver, so "Schalten = Ein" or the next
+        // color telegram brings the light back with that color instead of staying dark.
+        logDebugP("RGBW: all channels 0 -> switching off");
+        rgbwOff();
+        setDimmState(0, true, true);
+        currentState = false;
+        return false;
+    }
+
+    memcpy(currentColor, newColor, sizeof(currentColor));
+    const bool slider = rgbwSliderMode();
+    if (slider)
+        RgbwHelper::normalise(currentColor, _mix);
+    sendRgbwState();
+
+    if (slider)
+    {
+        // Brightness from the RGBW value: the largest channel is the level, so a color > 0 switches on (from off
+        // with the color, see rgbwRequestLevel) and always goes out together with its level.
+        uint8_t sliderArc = rgbwArcFromColor();
+        if (sliderArc == 0)
+            sliderArc = 1; // a color > 0 is "on", the smallest level at least
+        logDebugP("RGBW: brightness from the color value: %i %%, level %i", (int)(RgbwHelper::percentFromAmplitude(RgbwHelper::maxChannel(currentColor)) + 0.5f), sliderArc);
+        _winColor = true;
+        rgbwRequestLevel(sliderArc);
+        sendColorToMembers(); // before the level: the members scale their color status with the new mix
+        setDimmState(sliderArc, true, true);
+        currentState = true;
+    }
+    else
+    {
+        // color alone, through the collection window (merged with a level or switch-on that follows). At its end:
+        // switched-off channel = ACTIVATE (lamp stays off, status "off"), lit single channel = ACTIVATE, lit group =
+        // temporary color + DAPC with the group level (rgbwFlush)
+        rgbwRequestColor();
+    }
+    return true;
+}
+
+void DaliChannel::sendRgbwState()
+{
+    GroupObject &ko = knx.getGroupObject(calcKoNumber(DGW_Kocolor_rgb_state));
+    if (ko.valueSize() != RgbwHelper::DataLength)
+        return;
+
+    uint8_t data[RgbwHelper::DataLength];
+    RgbwHelper::encode(currentColor, data);
+
+    // sendKoStateOnChange() has no DPT for 6 byte color objects -> compare and write raw
+    uint8_t *state = ko.valueRef();
+    if (memcmp(state, data, RgbwHelper::DataLength) != 0)
+    {
+        memcpy(state, data, RgbwHelper::DataLength);
+        ko.objectWritten();
+    }
+}
+
 void DaliChannel::handleColorTW(GroupObject &ko)
 {
     uint16_t kelvin = ko.value(Dpt(7, 600));
@@ -933,6 +1307,11 @@ void DaliChannel::sendKoStateOnChange(uint16_t koNr, const KNXValue &value, cons
 
 void DaliChannel::setTemperature(uint16_t value)
 {
+    if (isRgbw())
+    {
+        logDebugP("RGBW: color temperature skipped (%i K)", value);
+        return;
+    }
     logDebugP("Set Kelvin: %i K", value);
     uint16_t mirek = 1000000.0 / value;
     //TODO check the colorType and then set RGB or TW or do nothing if it is no color Device
@@ -941,11 +1320,23 @@ void DaliChannel::setTemperature(uint16_t value)
     daliMaster.sendExtendedCommand(_channelIndex, 0x08, Dali::ExtendedCommandDT8::SET_TEMP_COLOUR_TEMPERATURE, _isGroup);
     daliMaster.sendExtendedCommand(_channelIndex, 0x08, Dali::ExtendedCommandDT8::ACTIVATE, _isGroup);
     sendKoStateOnChange(DGW_Kocolor_rgb_state, value, Dpt(7, 600));
+    sendColorToMembers();
 }
 
 void DaliChannel::setBrightness(uint8_t value)
 {
     logDebugP("Set Brightness: %i %%", value);
+    if (isRgbw())
+    {
+        // like Dimmen absolut: collection window, then (temporary color +) DAPC; status and last level follow
+        const uint8_t arc = DaliHelper::percentToArc(value);
+        if (arc == 0)
+            rgbwOff();
+        else
+            rgbwRequestLevel(arc);
+        setDimmState(arc, true);
+        return;
+    }
     uint8_t arc = DaliHelper::percentToArc(value);
     daliMaster.sendArc(_channelIndex, arc, _isGroup);
     // report the level that was really sent (raw byte, see setDimmState)
@@ -974,11 +1365,21 @@ void DaliChannel::queryActualLevel()
     _discardQuery = false;
 }
 
-void DaliChannel::sendColor()
+void DaliChannel::sendColor(bool activate)
 {
     // TODO only send every 100ms?
     uint8_t r, g, b;
     uint8_t colorType = _isGroup ? ParamDGWG_colorType : ParamDGW_colorType;
+    if (colorType == PT_colorType_RGBW)
+    {
+        // RGBW is always transmitted as RGB level + white level, "colorSpace" does not apply
+        if (rgbwSliderMode() && !RgbwHelper::isOff(_mix))
+            sendColorAsRGBW(_mix[0], _mix[1], _mix[2], _mix[3], activate); // mix only, the brightness goes as level
+        else
+            sendColorAsRGBW(currentColor[0], currentColor[1], currentColor[2], currentColor[3], activate);
+        return;
+    }
+
     if (colorType == PT_colorType_HSV)
     {
         ColorHelper::hsvToRGB(currentColor[0], currentColor[1], currentColor[2], r, g, b);
@@ -1012,6 +1413,31 @@ void DaliChannel::sendColorAsRGB(uint8_t r, uint8_t g, uint8_t b)
     daliMaster.sendExtendedCommand(_channelIndex, 0x08, Dali::ExtendedCommandDT8::ACTIVATE, _isGroup);
 }
 
+void DaliChannel::sendColorAsRGBW(uint8_t r, uint8_t g, uint8_t b, uint8_t w, bool activate)
+{
+    r = RgbwHelper::daliLevel(r);
+    g = RgbwHelper::daliLevel(g);
+    b = RgbwHelper::daliLevel(b);
+    w = RgbwHelper::daliLevel(w);
+    logDebugP("Send RGBW: %i %i %i %i%s", r, g, b, w, activate ? "" : " (temporary, activated by the following DAPC)");
+
+    // 1. RGB level (DTR0 = R, DTR1 = G, DTR2 = B)
+    daliMaster.sendSpecialCommand(Dali::SpecialCommand::SET_DTR, r);
+    daliMaster.sendSpecialCommand(Dali::SpecialCommand::SET_DTR1, g);
+    daliMaster.sendSpecialCommand(Dali::SpecialCommand::SET_DTR2, b);
+    daliMaster.sendExtendedCommand(_channelIndex, 0x08, Dali::ExtendedCommandDT8::SET_TEMP_RGB_LEVEL, _isGroup);
+
+    // 2. WAF level (DTR0 = W, DTR1 = Amber, DTR2 = free color); 255 = MASK = leave unchanged
+    daliMaster.sendSpecialCommand(Dali::SpecialCommand::SET_DTR, w);
+    daliMaster.sendSpecialCommand(Dali::SpecialCommand::SET_DTR1, 255);
+    daliMaster.sendSpecialCommand(Dali::SpecialCommand::SET_DTR2, 255);
+    daliMaster.sendExtendedCommand(_channelIndex, 0x08, Dali::ExtendedCommandDT8::SET_TEMP_WAF_LEVEL, _isGroup);
+
+    // 3. Apply both temporary values at once. Without ACTIVATE the following level command (DAPC) activates them.
+    if (activate)
+        daliMaster.sendExtendedCommand(_channelIndex, 0x08, Dali::ExtendedCommandDT8::ACTIVATE, _isGroup);
+}
+
 void DaliChannel::sendColorAsXY(uint8_t r, uint8_t g, uint8_t b)
 {
     uint16_t x;
@@ -1067,8 +1493,21 @@ void DaliChannel::setSwitchState(bool value, bool isSwitchCommand)
         ko.objectWritten();
 }
 
+// A new level command makes the level query after relative dimming obsolete: the driver would answer with a level
+// from the middle of the new fade (e.g. "on, 15 %" for a lamp that was just switched off).
+void DaliChannel::dropLevelQuery()
+{
+    if (_dimmDirection != DimmDirection::None)
+        return; // still dimming, the level comes from the queries
+    _dimmFinalQuery = false;
+    if (_queryId != 0)
+        _discardQuery = true; // already on its way, ignore the answer
+}
+
 void DaliChannel::setDimmState(uint8_t value, bool isDimmCommand, bool isLastCommand)
 {
+    dropLevelQuery();
+
     if (_dimmDirection == DimmDirection::None && value > 0)
     {
         if (isNight)
@@ -1086,6 +1525,8 @@ void DaliChannel::setDimmState(uint8_t value, bool isDimmCommand, bool isLastCom
         currentStep = value;
     }
 
+    rgbwSliderStatus(value);
+
     // raw DPT 5.001 byte: full resolution and a lamp that is on is never reported as 0%
     uint8_t raw = DaliHelper::arcToDpt5(value);
 
@@ -1135,6 +1576,12 @@ void DaliChannel::updateCurrentDimmValue()
 
         case DimmType::Color:
         {
+            if ((_isGroup ? ParamDGWG_colorType : ParamDGW_colorType) == PT_colorType_RGBW)
+            {
+                sendRgbwState();
+                break; // the members follow below
+            }
+
             uint32_t value = currentColor[2];
             value |= currentColor[1] << 8;
             value |= currentColor[0] << 16;
@@ -1156,6 +1603,8 @@ void DaliChannel::updateCurrentDimmValue()
             break;
         }
     }
+    if (currentDimmType == DimmType::Color)
+        sendColorToMembers();
 }
 
 void DaliChannel::setOnValue(uint8_t value)
@@ -1176,6 +1625,10 @@ void DaliChannel::setGroups(uint16_t groupBits, DaliChannel* groups)
             if((groupBits >> i) & 1)
             {
                 groups[i].setDimmRef(_channelIndex);
+                // the color of a group is only tracked for members with the same color type
+                uint8_t groupType = groups[i].groupColorType();
+                if (groupType != NoColorType && groupType != groupColorType())
+                    logWarningP("Group %i: color type of this EVG differs from the group, the group color is not tracked here", i);
             }
         }
     }
@@ -1196,14 +1649,79 @@ void DaliChannel::setMembers(DaliChannel* channels)
         _members = channels;
 }
 
+// Color type for the group color tracking: NoColorType for a channel that is not a color device (DT8) or a group
+// that is not a color group
+uint8_t DaliChannel::groupColorType()
+{
+    if (!_isConfigured)
+        return NoColorType;
+    if (_isGroup)
+        return ParamDGWG_deviceType == PT_groupType_color ? ParamDGWG_colorType : NoColorType;
+    return ParamDGW_deviceType == PT_deviceType_DT8 ? ParamDGW_colorType : NoColorType;
+}
+
+// Group: a color command also changes the color of all members with the same color type (like the level, see
+// setDimmState). Nothing goes to the DALI bus, only the stored color and the color status of the members follow.
+void DaliChannel::sendColorToMembers()
+{
+    if (!_isGroup || _members == nullptr)
+        return;
+    uint8_t type = groupColorType();
+    if (type == NoColorType)
+        return;
+    for (int i = 0; i < ChannelCount; i++)
+        _members[i].setGroupColor(_channelIndex, type, *this);
+}
+
+void DaliChannel::setGroupColor(uint16_t group, uint8_t colorType, DaliChannel &source)
+{
+    if (_isGroup || !(_groups & (1 << group)) || groupColorType() != colorType)
+        return;
+    memcpy(currentColor, source.currentColor, sizeof(currentColor));
+    if (colorType == PT_colorType_RGBW)
+    {
+        if (rgbwSliderMode())
+            RgbwHelper::normalise(currentColor, _mix);
+        rgbwCancel();
+        _colorSent = true; // the driver gets the group color, relative dimming of this EVG may cut off its fade
+        sendRgbwState();
+        return;
+    }
+    copyKoState(source, DGW_Kocolor_rgb_state);
+    if (colorType == PT_colorType_RGB || colorType == PT_colorType_HSV)
+    {
+        copyKoState(source, DGW_Kocolor_red_state);
+        copyKoState(source, DGW_Kocolor_green_state);
+        copyKoState(source, DGW_Kocolor_blue_state);
+    }
+}
+
+// copies the value of a status object of the group (same color type, same object size) and sends it on change
+void DaliChannel::copyKoState(DaliChannel &source, uint16_t koNr)
+{
+    GroupObject &src = knx.getGroupObject(source.calcKoNumber(koNr));
+    GroupObject &dst = knx.getGroupObject(calcKoNumber(koNr));
+    if (src.valueSize() != dst.valueSize())
+        return;
+    if (memcmp(dst.valueRef(), src.valueRef(), dst.valueSize()) != 0)
+    {
+        memcpy(dst.valueRef(), src.valueRef(), dst.valueSize());
+        dst.objectWritten();
+    }
+}
+
 void DaliChannel::setGroupState(uint16_t group, bool state)
 {
     if (!_isConfigured)
         return;
     if (group == AllGroups || _groups & (1 << group))
     {
+        dropLevelQuery();
         syncCurrentState(state);
         setSwitchState(state, false);
+        // RGBW: a pending collection window is dropped
+        if (isRgbw())
+            rgbwCancel();
     }
 }
 
@@ -1212,7 +1730,12 @@ void DaliChannel::setGroupState(uint16_t group, uint8_t value)
     if (!_isConfigured)
         return;
     if (group == AllGroups || _groups & (1 << group))
+    {
         applyLevel(value);
+        // RGBW: a pending collection window is dropped
+        if (isRgbw())
+            rgbwCancel();
+    }
 }
 
 void DaliChannel::setMinArc(uint8_t min)
diff --git a/src/DaliChannel.h b/src/DaliChannel.h
index 756355f..48d68f2 100644
--- a/src/DaliChannel.h
+++ b/src/DaliChannel.h
@@ -8,11 +8,17 @@
 #include "DaliConstants.h"
 
 #define DimmInterval 200
+// RGBW collection window (ms): telegrams that arrive within this time (Home Assistant: color and brightness ~20 ms
+// apart) are merged into one DALI command (temporary color + DAPC = one fade). Every RGBW command goes through the
+// window, also a color to a switched-off channel. 0 = send at once. Changeable at runtime: console command "aawin".
+#define RgbwWindowMs 80
 #define DimmStatusInterval 500
 
 class DaliChannel : public OpenKNX::Channel
 {
 	public:
+		// RGBW: collection window (console "aawin")
+		static inline uint16_t rgbwWindowMs = RgbwWindowMs;
         static constexpr uint16_t AllGroups = DaliConstants::AllGroups;
 
         DaliChannel(Dali::Master &master);
@@ -20,6 +26,12 @@ class DaliChannel : public OpenKNX::Channel
 
 		void loop() override;
 		void loop1();
+
+		// RGBW (DPT 251.600), see the concept comment in DaliChannel.cpp
+		bool isRgbw();
+		void rgbwOff();
+		void rgbwCancel();
+
 		void setup() override;
 		void processInputKo(GroupObject &ko) override;
 		const bool isConfigured();
@@ -30,6 +42,10 @@ class DaliChannel : public OpenKNX::Channel
 		void setOnValue(uint8_t value);
 		void setGroups(uint16_t groupBits, DaliChannel* groups);
 		void setMembers(DaliChannel* channels);
+		// color type for the group color tracking (NoColorType: no color device / no color group)
+		static const uint8_t NoColorType = 255;
+		uint8_t groupColorType();
+		void setGroupColor(uint16_t group, uint8_t colorType, DaliChannel &source);
 		void setDimmRef(uint8_t ref);
 		void setGroupState(uint16_t group, bool state);
 		void setGroupState(uint16_t group, uint8_t value);
@@ -113,8 +129,8 @@ class DaliChannel : public OpenKNX::Channel
 		uint8_t currentStep = 0;
 		//Current lock state
 		bool currentIsLocked = false;
-		//Current color
-		uint8_t currentColor[4];
+		//Current color (R, G, B, W). With xyY the 4 bytes are used as two 16 bit values.
+		uint8_t currentColor[4] = {0, 0, 0, 0};
 
 		//Querying current state
 		uint32_t _queryId = 0;
@@ -122,9 +138,36 @@ class DaliChannel : public OpenKNX::Channel
 		uint16_t _queryInterval = 0;
 		unsigned long _lastValueQuery = 0;
 
+		// RGBW collection window: newest requested level (0 = none), color changed, request came while off
+		bool _winPending = false;
+		unsigned long _winAt = 0;
+		uint8_t _winLevel = 0;
+		bool _winColor = false;
+		bool _winFromOff = false;
+		// RGBW relative dimming: color sent since the last scene/broadcast/off; color to be sent again after dimming
+		bool _colorSent = false;
+		bool _dimmColorPending = false;
+		void rgbwRequestLevel(uint8_t arc);
+		void rgbwRequestColor();
+		void rgbwStartWindow();
+		void rgbwFlush();
+		void loopRgbwWindow();
+		uint8_t rgbwStoredLevel();
+		uint8_t rgbwOnValue();
+
+		// RGBW brightness from the color value ("slider" mode, parameter rgbwBri): the largest channel of the RGBW
+		// value is the brightness (255 = 100 %), the ratio of the channels is the color mix. The driver ignores
+		// the amplitude of color values (it normalises), so the level is sent as an own level command and the
+		// color as normalised mix (_mix, largest channel 255). The color status shows mix x level.
+		uint8_t _mix[4] = {0, 0, 0, 0};
+		bool rgbwSliderMode();
+		uint8_t rgbwArcFromColor();
+		void rgbwSliderStatus(uint8_t arc);
+
 		//Turn-on with last value
-		uint8_t _lastDayValue = 100;
-		uint8_t _lastNightValue = 10;
+		// DALI arc values (not percent): 100 % and 10 % until the first level is known
+		uint8_t _lastDayValue = DaliHelper::percentToArc((uint8_t)100);
+		uint8_t _lastNightValue = DaliHelper::percentToArc((uint8_t)10);
 
 		//Group membership
 		uint16_t _groups = 0;
@@ -136,9 +179,12 @@ class DaliChannel : public OpenKNX::Channel
 		void stepDimmColor();
 		void handleDimmLevel(uint8_t level);
 		void stopDimming();
+		void dropLevelQuery();
 		void loopStaircase();
 		void loopQueryLevel();
 		uint16_t calcKoNumber(int asap);
+		void sendColorToMembers();
+		void copyKoState(DaliChannel &source, uint16_t koNr);
 		void setSwitchState(bool value, bool isSwitchCommand = true);
 		void setDimmState(uint8_t value, bool isDimmCommand = true, bool isLastCommand = false);
 		void applyLevel(uint8_t arc);
@@ -146,8 +192,10 @@ class DaliChannel : public OpenKNX::Channel
 		bool useHclBrightness();
 		bool useHclTemperature();
 		void updateCurrentDimmValue();
-		void sendColor();
+		void sendColor(bool activate = true); // activate = false: RGBW only, temporary color without ACTIVATE
 		void sendColorAsRGB(uint8_t r, uint8_t g, uint8_t b);
+		void sendColorAsRGBW(uint8_t r, uint8_t g, uint8_t b, uint8_t w, bool activate = true);
+		void sendRgbwState();
 		void sendColorAsXY(uint8_t r, uint8_t g, uint8_t b);
 		void sendKoStateOnChange(uint16_t koNr, const KNXValue &value, const Dpt &type);
 		void setTemperature(uint16_t value);
@@ -165,6 +213,7 @@ class DaliChannel : public OpenKNX::Channel
 		void handleColorRGB(GroupObject &ko);
 		void handleColorTW(GroupObject &ko);
 		void handleColorXYY(GroupObject &ko);
+		bool handleColorRGBW(GroupObject &ko);
 		void koHandleColorRel(GroupObject &ko, ColorChannel channel);
 		void koHandleColorAbs(GroupObject &ko, ColorChannel channel);
 		void koHandleHclCurve(GroupObject &ko);
diff --git a/src/DaliModule.cpp b/src/DaliModule.cpp
index bc7977f..adc78fc 100644
--- a/src/DaliModule.cpp
+++ b/src/DaliModule.cpp
@@ -1,4 +1,6 @@
 #include "DaliModule.h"
+#include "RgbwHelper.h"
+#include <cctype>
 #include "OpenKNX/DateTime.h"
 
 #ifdef ARDUINO_ARCH_ESP32
@@ -352,6 +354,10 @@ void DaliModule::showHelp()
     openknx.console.printHelpLine("stepUp", "stepUp xyy => send x times StepUp to evg y");
     openknx.console.printHelpLine("stepDown", "stepDown xyy => send x times StepDown to evg y");
     openknx.console.printHelpLine("getLvl", "getLvl yy => get level of evg y");
+    openknx.console.printHelpLine("getCol", "getCol yy [sel] => DT8 color query of evg y (diagnosis); sel = DTR0 selector, without: R/G/B/W report (233-236), actual (9-12), temporary (201-204)");
+    openknx.console.printHelpLine("aastat", "aastat => RGBW: read the DT8 automatic activation (gear features/status) of all configured RGBW channels");
+    openknx.console.printHelpLine("aaon", "aaon [yy] => RGBW: switch DT8 automatic activation on permanently (stored in the driver); without yy all configured RGBW channels");
+    openknx.console.printHelpLine("aawin", "aawin nnn => RGBW collection window in ms, telegrams within it go out as one command (default 80, 0 = at once)");
 }
 
 bool DaliModule::processCommand(const std::string cmd, bool diagnoseKo)
@@ -400,12 +406,45 @@ bool DaliModule::processCommand(const std::string cmd, bool diagnoseKo)
         return true;
     }
 
+    if (command == "aawin")
+    {
+        if (!hasArg || arg.empty() || arg.length() > 4 || arg.find_first_not_of("0123456789") != std::string::npos)
+        {
+            logErrorP("aawin nnn (ms, 0-1000, 0 = send at once), now %i", DaliChannel::rgbwWindowMs);
+            return true;
+        }
+        int v = std::stoi(arg);
+        if (v > 1000)
+            v = 1000;
+        DaliChannel::rgbwWindowMs = v;
+        logInfoP("RGBW collection window = %i ms", v);
+        return true;
+    }
+
     if (command == "getLvl")
     {
         cmdHandleGetLvl(hasArg, arg);
         return true;
     }
 
+    if (command == "getCol")
+    {
+        cmdHandleGetCol(hasArg, arg);
+        return true;
+    }
+
+    if (command == "aastat")
+    {
+        cmdHandleAaStat();
+        return true;
+    }
+
+    if (command == "aaon")
+    {
+        cmdHandleAaOn(hasArg, arg);
+        return true;
+    }
+
     return false;
 }
 
@@ -471,6 +510,131 @@ void DaliModule::cmdHandleGetLvl(bool hasArg, std::string arg)
         logErrorP("Fehler beim Auslesen %i", resp);
 }
 
+// Diagnosis for the color of a DT8 driver (RGBW restore at start): asks QUERY_COLOUR_TYPE_FEATURES,
+// QUERY_COLOUR_STATUS and QUERY_COLOUR_VALUE (DTR0 = selector) and logs the raw answers. Changes nothing.
+// QUERY_COLOUR_VALUE answers the high byte, the low byte is in DTR0 afterwards (DTR1 is logged as well).
+void DaliModule::cmdHandleGetCol(bool hasArg, std::string arg)
+{
+    bool ok = hasArg && arg.length() >= 2 && std::isdigit((unsigned char)arg[0]) && std::isdigit((unsigned char)arg[1]);
+    int sel = -1;
+    if (ok && arg.length() > 2)
+    {
+        ok = arg.length() >= 4 && arg.length() <= 6 && arg[2] == ' ' && arg.find_first_not_of("0123456789", 3) == std::string::npos;
+        if (ok)
+            sel = std::stoi(arg.substr(3));
+        if (ok && sel > 255)
+            ok = false;
+    }
+    else if (ok && arg.length() != 2)
+        ok = false;
+    if (!ok)
+    {
+        logErrorP("Argument is invalid!");
+        logIndentUp();
+        logErrorP("getCol yy [sel]");
+        logErrorP("yy  = Address of device (only short address)");
+        logErrorP("sel = DTR0 selector 0-255 for QUERY_COLOUR_VALUE (default: 233-236 report, 9-12 actual, 201-204 temporary; each R,G,B,W)");
+        logIndentDown();
+        return;
+    }
+    uint8_t addr = std::stoi(arg.substr(0, 2));
+    if (addr > 63)
+    {
+        logErrorP("Short Address is invalid!");
+        return;
+    }
+
+    daliMaster.sendSpecialCommand(Dali::SpecialCommand::ENABLE_DT, 0x08);
+    int16_t features = getInfo(addr, Dali::ExtendedCommandDT8::QUERY_COLOUR_TYPE_FEATURES);
+    daliMaster.sendSpecialCommand(Dali::SpecialCommand::ENABLE_DT, 0x08);
+    int16_t status = getInfo(addr, Dali::ExtendedCommandDT8::QUERY_COLOUR_STATUS);
+    logInfoP("EVG %i color type features %i (0x%02X), color status %i (0x%02X)  [-1 = no answer]", addr, features, features & 0xFF, status, status & 0xFF);
+
+    static const uint8_t defaults[] = {233, 234, 235, 236, 9, 10, 11, 12, 201, 202, 203, 204};
+    const uint8_t count = sel >= 0 ? 1 : sizeof(defaults) / sizeof(defaults[0]);
+    for (uint8_t i = 0; i < count; i++)
+    {
+        uint8_t s = sel >= 0 ? (uint8_t)sel : defaults[i];
+        daliMaster.sendSpecialCommand(Dali::SpecialCommand::SET_DTR, s);
+        daliMaster.sendSpecialCommand(Dali::SpecialCommand::ENABLE_DT, 0x08);
+        int16_t high = getInfo(addr, Dali::ExtendedCommandDT8::QUERY_COLOUR_VALUE);
+        int16_t dtr0 = getInfo(addr, Dali::Command::QUERY_DTR);
+        int16_t dtr1 = getInfo(addr, Dali::Command::QUERY_DTR1);
+        logInfoP("EVG %i color value sel %i: answer %i (0x%02X), DTR0 %i, DTR1 %i  [-1 = no answer]", addr, s, high, high & 0xFF, dtr0, dtr1);
+    }
+}
+
+// DT8 "automatic activation" (gear features/status bit 0): a temporary color is taken over by the next arc power
+// command (DAPC) without ACTIVATE. RGBW depends on it. Console only, never at start:
+// "aastat" reads it from all configured RGBW channels, "aaon [yy]" switches it on permanently (stored in the driver).
+int16_t DaliModule::rgbwQueryGearFeatures(uint8_t addr)
+{
+    daliMaster.sendSpecialCommand(Dali::SpecialCommand::ENABLE_DT, 0x08);
+    return getInfo(addr, Dali::ExtendedCommandDT8::QUERY_GEAR_FEATURES);
+}
+
+void DaliModule::cmdHandleAaStat()
+{
+    uint8_t count = 0;
+    for (int i = 0; i < ChannelCount; i++)
+    {
+        if (!channels[i].isConfigured() || !channels[i].isRgbw())
+            continue;
+        count++;
+        int16_t f = rgbwQueryGearFeatures(i);
+        if (f < 0)
+            logErrorP("EVG %i: gear features/status no answer", i);
+        else
+            logInfoP("EVG %i: gear features/status 0x%02X, automatic activation %s", i, f & 0xFF, (f & 0x01) ? "ON" : "OFF");
+    }
+    if (count == 0)
+        logInfoP("no configured RGBW channel");
+}
+
+void DaliModule::cmdHandleAaOn(bool hasArg, std::string arg)
+{
+    int target = -1; // -1 = all configured RGBW channels
+    if (hasArg && !arg.empty())
+    {
+        if (arg.length() > 2 || arg.find_first_not_of("0123456789") != std::string::npos || std::stoi(arg) > 63)
+        {
+            logErrorP("aaon [yy]  (yy = short address 0-63, without = all configured RGBW channels)");
+            return;
+        }
+        target = std::stoi(arg);
+    }
+
+    for (int i = 0; i < ChannelCount; i++)
+    {
+        if (target >= 0 ? i != target : (!channels[i].isConfigured() || !channels[i].isRgbw()))
+            continue;
+
+        int16_t before = rgbwQueryGearFeatures(i);
+        if (before < 0)
+        {
+            logErrorP("EVG %i: no answer, skipped", i);
+            continue;
+        }
+        if (before & 0x01)
+        {
+            logInfoP("EVG %i: automatic activation already ON (0x%02X)", i, before & 0xFF);
+            continue;
+        }
+
+        // STORE GEAR FEATURES/STATUS is a configuration command: it has to be received twice within 100 ms, with no
+        // other command in between (DTR0, ENABLE DT 8, command, command).
+        daliMaster.sendSpecialCommand(Dali::SpecialCommand::SET_DTR, 0x01); // bit 0 = automatic activation
+        daliMaster.sendSpecialCommand(Dali::SpecialCommand::ENABLE_DT, 0x08);
+        daliMaster.sendCommand(i, Dali::ExtendedCommandDT8::STORE_GEAR_FEATURES);
+        daliMaster.sendCommand(i, Dali::ExtendedCommandDT8::STORE_GEAR_FEATURES);
+        int16_t after = rgbwQueryGearFeatures(i);
+        bool on = after >= 0 && (after & 0x01);
+        logInfoP("EVG %i: gear features/status now 0x%02X, automatic activation %s", i, after & 0xFF, on ? "ON" : "OFF");
+        if (!on)
+            logErrorP("EVG %i: automatic activation could not be switched on (driver may not support it)", i);
+    }
+}
+
 void DaliModule::cmdHandleScan(bool hasArg, std::string arg)
 {
     if (!hasArg || arg.length() != 4)
@@ -678,6 +842,11 @@ void DaliModule::processGlobalKo(int koNum, GroupObject &ko)
             koHandleDimm(ko);
             break;
 
+        // broadcast RGBW (color + level in one command, the channels keep their state)
+        case DGW_Kobroadcast_rgbw:
+            koHandleBroadcastRgbw(ko);
+            break;
+
         // Tag/Nacht Objekt
         case DGW_Kodaynight:
             koHandleDayNight(ko);
@@ -702,12 +871,86 @@ void DaliModule::koHandleSwitch(GroupObject &ko)
 {
     bool value = ko.value(DPT_Switch);
     logDebugP("Broadcast Switch %i", value);
-    daliMaster.sendArc(BroadcastAddress, value ? 0xFE : 0x00, true);
+    if (value)
+        broadcastOn();
+    else
+        broadcastOff();
 
     broadcastGroupState(value);
     logDebugP("Broadcast Switch set");
 }
 
+// Broadcast on: DAPC 254 to everybody, level only, no color: every RGBW lamp comes in
+// the color stored in its driver. The states follow in broadcastGroupState.
+void DaliModule::broadcastOn()
+{
+    rgbwCancelAll();
+    daliMaster.sendArc(BroadcastAddress, 0xFE, true);
+}
+
+// Broadcast off: one DAPC 0 to everybody
+void DaliModule::broadcastOff()
+{
+    rgbwCancelAll();
+    daliMaster.sendArc(BroadcastAddress, 0x00, true);
+}
+
+// Broadcast RGBW (DPT 251.600): color and level to everybody in ONE command (temporary color + DAPC to the
+// broadcast address). The level is the largest channel (like the slider mode), the color the mix of the channels.
+// The color only reaches RGBW drivers (DT8 RGBWAF), the level reaches all drivers. Channels and groups keep their
+// own stored state and no status is sent: the broadcast is a temporary state of the lamps.
+// All channels 0 = DAPC 0 to everybody.
+void DaliModule::koHandleBroadcastRgbw(GroupObject &ko)
+{
+    if (ko.valueSize() != RgbwHelper::DataLength)
+    {
+        logErrorP("Broadcast RGBW: unexpected object size %i", (int)ko.valueSize());
+        return;
+    }
+    uint8_t color[4] = {0, 0, 0, 0};
+    const uint8_t valid = RgbwHelper::decode(ko.valueRef(), color);
+    if (valid == 0)
+    {
+        logDebugP("Broadcast RGBW: no valid channel in telegram, ignored");
+        return;
+    }
+    rgbwCancelAll();
+    if (RgbwHelper::isOff(color))
+    {
+        logDebugP("Broadcast RGBW: all channels 0 -> DAPC 0 to everybody");
+        daliMaster.sendArc(BroadcastAddress, 0x00, true);
+        return;
+    }
+    uint8_t mix[4];
+    RgbwHelper::normalise(color, mix);
+    uint8_t arc = DaliHelper::percentToArc(RgbwHelper::percentFromAmplitude(RgbwHelper::maxChannel(color)));
+    if (arc == 0)
+        arc = 1;
+    logDebugP("Broadcast RGBW: %i %i %i %i -> mix %i %i %i %i, level %i (one fade)", color[0], color[1], color[2], color[3], mix[0], mix[1], mix[2], mix[3], arc);
+
+    daliMaster.sendSpecialCommand(Dali::SpecialCommand::SET_DTR, RgbwHelper::daliLevel(mix[0]));
+    daliMaster.sendSpecialCommand(Dali::SpecialCommand::SET_DTR1, RgbwHelper::daliLevel(mix[1]));
+    daliMaster.sendSpecialCommand(Dali::SpecialCommand::SET_DTR2, RgbwHelper::daliLevel(mix[2]));
+    daliMaster.sendExtendedCommand(BroadcastAddress, 0x08, Dali::ExtendedCommandDT8::SET_TEMP_RGB_LEVEL, true);
+    daliMaster.sendSpecialCommand(Dali::SpecialCommand::SET_DTR, RgbwHelper::daliLevel(mix[3]));
+    daliMaster.sendSpecialCommand(Dali::SpecialCommand::SET_DTR1, 255);
+    daliMaster.sendSpecialCommand(Dali::SpecialCommand::SET_DTR2, 255);
+    daliMaster.sendExtendedCommand(BroadcastAddress, 0x08, Dali::ExtendedCommandDT8::SET_TEMP_WAF_LEVEL, true);
+    daliMaster.sendArc(BroadcastAddress, arc, true); // activates the temporary color (automatic activation)
+}
+
+// A DALI scene changes levels (and colors) in the drivers: RGBW channels and groups drop a pending collection window
+// and their level target
+void DaliModule::rgbwCancelAll()
+{
+    for (int i = 0; i < ChannelCount; i++)
+        if (channels[i].isConfigured() && channels[i].isRgbw())
+            channels[i].rgbwCancel();
+    for (int i = 0; i < GroupCount; i++)
+        if (groups[i].isConfigured() && groups[i].isRgbw())
+            groups[i].rgbwCancel();
+}
+
 void DaliModule::koHandleDimm(GroupObject &ko)
 {
     // read the raw byte: Dpt(5, 1) rounds to whole percent
@@ -793,6 +1036,7 @@ void DaliModule::koHandleScene(GroupObject &ko)
             continue;
 
         logDebugP("Found scene number: %u, save: %u", i, save);
+        rgbwCancelAll(); // a scene changes levels and colors in the drivers
         if (save && !ParamDGWS_save)
         {
             logDebugP("Save not allowed. Skip!");
diff --git a/src/DaliModule.group.templ.xml b/src/DaliModule.group.templ.xml
index ba96936..b04d32b 100644
--- a/src/DaliModule.group.templ.xml
+++ b/src/DaliModule.group.templ.xml
@@ -44,7 +44,7 @@
                 <Memory CodeSegment="%AID%_RS-04-00000" Offset="0" BitOffset="7" />
               </Parameter>
               <Parameter Id="%AID%_P-%T%3%CC%019" Name="%C%colorType" ParameterType="%AID%_PT-colorType" Text="Farbe ansteuern per" Value="0">
-                <Memory CodeSegment="%AID%_RS-04-00000" Offset="4" BitOffset="2" />
+                <Memory CodeSegment="%AID%_RS-04-00000" Offset="17" BitOffset="2" />
               </Parameter>
               <Parameter Id="%AID%_P-%T%3%CC%020" Name="%C%colorSpace" ParameterType="%AID%_PT-colorSpace" Text="Farbe übertragen per" Value="1">
                 <Memory CodeSegment="%AID%_RS-04-00000" Offset="3" BitOffset="7" />
@@ -73,7 +73,7 @@
               <Parameter Id="%AID%_P-%T%3%CC%030" Name="%C%hclStart" ParameterType="%AID%_PT-hclStart" Text="HCL anwenden" Value="0">
                 <Memory CodeSegment="%AID%_RS-04-00000" Offset="5" BitOffset="7" />
               </Parameter>
-              <Parameter Id="%AID%_P-%T%3%CC%029" Name="%C%dimmLock" ParameterType="%AID%_PT-dimmLock" Text="Einschalten bei rlativ" Value="0">
+              <Parameter Id="%AID%_P-%T%3%CC%029" Name="%C%dimmLock" ParameterType="%AID%_PT-dimmLock" Text="Einschalten bei relativ" Value="0">
                 <Memory CodeSegment="%AID%_RS-04-00000" Offset="14" BitOffset="4" />
               </Parameter>
               <Parameter Id="%AID%_P-%T%3%CC%031" Name="%C%hcl_manu_bri" ParameterType="%AID%_PT-checkbox" Text="Helligkeit geändert wird" Value="0">
@@ -89,6 +89,9 @@
                 <Memory CodeSegment="%AID%_RS-04-00000" Offset="17" BitOffset="1" />
               </Parameter>
               <Parameter Id="%AID%_P-%T%3%CC%035" Name="%C%scene" ParameterType="%AID%_PT-noyes" Text="Szenenobjekt" Value="0" />
+              <Parameter Id="%AID%_P-%T%3%CC%036" Name="%C%rgbwBri" ParameterType="%AID%_PT-rgbwBri" Text="Helligkeit bei RGBW" Value="0">
+                <Memory CodeSegment="%AID%_RS-04-00000" Offset="17" BitOffset="5" />
+              </Parameter>
             </Parameters>
             <ParameterRefs>
               <ParameterRef RefId="%AID%_P-%T%3%CC%001" Id="%AID%_P-%T%3%CC%001_R-%T%3%CC%00101" Name="%C%name" />
@@ -121,6 +124,7 @@
               <ParameterRef RefId="%AID%_P-%T%3%CC%033" Id="%AID%_P-%T%3%CC%033_R-%T%3%CC%03301" Name="%C%hcl_auto_off" />
               <ParameterRef RefId="%AID%_P-%T%3%CC%034" Id="%AID%_P-%T%3%CC%034_R-%T%3%CC%03401" Name="%C%hcl_auto_day" />
               <ParameterRef RefId="%AID%_P-%T%3%CC%035" Id="%AID%_P-%T%3%CC%035_R-%T%3%CC%03501" Name="%C%scene" />
+              <ParameterRef RefId="%AID%_P-%T%3%CC%036" Id="%AID%_P-%T%3%CC%036_R-%T%3%CC%03601" Name="%C%rgbwBri" />
             </ParameterRefs>
             <ComObjectTable>
               <ComObject Id="%AID%_O-%T%3%CC%000" Name="%C%switch" Text="G%C-1% {{0}}" Number="%K0%" FunctionText="Schalten" ObjectSize="1 Bit" ReadFlag="Disabled" WriteFlag="Enabled" CommunicationFlag="Enabled" TransmitFlag="Disabled" UpdateFlag="Disabled" ReadOnInitFlag="Disabled" DatapointType="DPST-1-1" />
@@ -173,6 +177,8 @@
               <ComObjectRef RefId="%AID%_O-%T%3%CC%007" Id="%AID%_O-%T%3%CC%007_R-%T%3%CC%00703" FunctionText="Farbtemperatur Status" DatapointType="DPST-7-600" ObjectSize="2 Bytes" TextParameterRefId="%AID%_P-%T%3%CC%001_R-%T%3%CC%00101" />
               <ComObjectRef RefId="%AID%_O-%T%3%CC%006" Id="%AID%_O-%T%3%CC%006_R-%T%3%CC%00604" FunctionText="Farbe xyY / xy" TextParameterRefId="%AID%_P-%T%3%CC%001_R-%T%3%CC%00101" />
               <ComObjectRef RefId="%AID%_O-%T%3%CC%007" Id="%AID%_O-%T%3%CC%007_R-%T%3%CC%00704" FunctionText="Farbe xyY / xy Status" TextParameterRefId="%AID%_P-%T%3%CC%001_R-%T%3%CC%00101" />
+              <ComObjectRef RefId="%AID%_O-%T%3%CC%006" Id="%AID%_O-%T%3%CC%006_R-%T%3%CC%00605" FunctionText="Farbe RGBW" DatapointType="DPST-251-600" ObjectSize="6 Bytes" TextParameterRefId="%AID%_P-%T%3%CC%001_R-%T%3%CC%00101" />
+              <ComObjectRef RefId="%AID%_O-%T%3%CC%007" Id="%AID%_O-%T%3%CC%007_R-%T%3%CC%00705" FunctionText="Farbe RGBW Status" DatapointType="DPST-251-600" ObjectSize="6 Bytes" TextParameterRefId="%AID%_P-%T%3%CC%001_R-%T%3%CC%00101" />
               <ComObjectRef RefId="%AID%_O-%T%3%CC%017" Id="%AID%_O-%T%3%CC%017_R-%T%3%CC%01701" TextParameterRefId="%AID%_P-%T%3%CC%001_R-%T%3%CC%00101" />
               <ComObjectRef RefId="%AID%_O-%T%3%CC%018" Id="%AID%_O-%T%3%CC%018_R-%T%3%CC%01801" TextParameterRefId="%AID%_P-%T%3%CC%001_R-%T%3%CC%00101" />
             </ComObjectRefs>
@@ -249,7 +255,7 @@
                         </when>
                       </choose>
                       <ParameterSeparator Id="%AID%_PS-nnn" Text="Farbe" UIHint="Headline" Icon="palette-custom" />
-                      <ParameterRefRef RefId="%AID%_P-%T%3%CC%019_R-%T%3%CC%01901" />
+                      <ParameterRefRef RefId="%AID%_P-%T%3%CC%019_R-%T%3%CC%01901" HelpContext="DGW-Gruppe-Farbtyp" />
                       <choose ParamRefId="%AID%_P-%T%3%CC%019_R-%T%3%CC%01901">
                         <when test="=0">
                           <ParameterRefRef RefId="%AID%_P-%T%3%CC%020_R-%T%3%CC%02001" />
@@ -288,6 +294,21 @@
                           <ComObjectRefRef RefId="%AID%_O-%T%3%CC%006_R-%T%3%CC%00604" />
                           <ComObjectRefRef RefId="%AID%_O-%T%3%CC%007_R-%T%3%CC%00704" />
                         </when>
+                        <when test="=4">
+                          <choose ParamRefId="%AID%_P-%T%3%CC%004_R-%T%3%CC%00401">
+                            <when test="1">
+                              <ParameterSeparator Id="%AID%_PS-nnn" Text="Diese Konfiguration ist nicht zulässig. RGBW kann nicht mit der Betriebsart Treppenlicht verwendet werden." UIHint="Error" />
+                            </when>
+                          </choose>
+                          <ParameterRefRef RefId="%AID%_P-%T%3%CC%036_R-%T%3%CC%03601" />
+                          <choose ParamRefId="%AID%_P-%T%3%CC%036_R-%T%3%CC%03601">
+                            <when test="=1">
+                              <ParameterSeparator Id="%AID%_PS-nnn" Text="Der größte Kanal des RGBW-Werts ist die Helligkeit (z. B. Home Assistant ohne Helligkeitsadresse). Das Objekt &quot;Dimmen absolut&quot; stellt den Pegel weiterhin direkt, der RGBW-Status passt sich an." UIHint="Information" />
+                            </when>
+                          </choose>
+                          <ComObjectRefRef RefId="%AID%_O-%T%3%CC%006_R-%T%3%CC%00605" />
+                          <ComObjectRefRef RefId="%AID%_O-%T%3%CC%007_R-%T%3%CC%00705" />
+                        </when>
                       </choose>
                       <choose ParamRefId="%AID%_P-%T%3%CC%020_R-%T%3%CC%02001">
                         <when test="!=0">
@@ -305,6 +326,14 @@
                       <ComObjectRefRef RefId="%AID%_O-%T%3%CC%018_R-%T%3%CC%01801" />
                     </when>
                   </choose>
+                  <choose ParamRefId="%AID%_P-%T%3%CC%004_R-%T%3%CC%00401">
+                    <when test="1">
+                      <ParameterSeparator Id="%AID%_PS-nnn" Text="Treppenlicht" UIHint="Headline" Icon="timer-outline" />
+                      <ParameterRefRef RefId="%AID%_P-%T%3%CC%006_R-%T%3%CC%00601" />
+                      <ParameterRefRef RefId="%AID%_P-%T%3%CC%007_R-%T%3%CC%00701" />
+                      <ParameterRefRef RefId="%AID%_P-%T%3%CC%005_R-%T%3%CC%00501" />
+                    </when>
+                  </choose>
                   <choose ParamRefId="%AID%_P-%T%3%CC%003_R-%T%3%CC%00301">
                     <when test="1">
                       <ComObjectRefRef RefId="%AID%_O-%T%3%CC%005_R-%T%3%CC%00501" />
@@ -324,14 +353,6 @@
                       </choose>
                     </when>
                   </choose>
-                  <choose ParamRefId="%AID%_P-%T%3%CC%004_R-%T%3%CC%00401">
-                    <when test="1">
-                      <ParameterSeparator Id="%AID%_PS-nnn" Text="Treppenlicht" UIHint="Headline" Icon="timer-outline" />
-                      <ParameterRefRef RefId="%AID%_P-%T%3%CC%006_R-%T%3%CC%00601" />
-                      <ParameterRefRef RefId="%AID%_P-%T%3%CC%007_R-%T%3%CC%00701" />
-                      <ParameterRefRef RefId="%AID%_P-%T%3%CC%005_R-%T%3%CC%00501" />
-                    </when>
-                  </choose>
                 </when>
               </choose>
             </ParameterBlock>
diff --git a/src/DaliModule.h b/src/DaliModule.h
index 4185b5f..26667d4 100644
--- a/src/DaliModule.h
+++ b/src/DaliModule.h
@@ -69,6 +69,10 @@ class DaliModule : public OpenKNX::Module
 		uint8_t _currentIdentifyDevice = 0;
 #endif
 		bool _currentLockState = false;
+		void broadcastOff();
+		void broadcastOn();
+		void rgbwCancelAll();
+		void koHandleBroadcastRgbw(GroupObject &ko);
 		int16_t getInfo(byte address, uint8_t command, uint8_t additional = 0);
 		uint32_t readMemoryBank0(byte address, uint8_t start, uint8_t end, uint8_t *result, bool stopOnError);
 	
@@ -130,6 +134,10 @@ class DaliModule : public OpenKNX::Module
 		void cmdHandleStepUp(bool hasArg, std::string arg);
 		void cmdHandleStepDown(bool hasArg, std::string arg);
 		void cmdHandleGetLvl(bool hasArg, std::string arg);
+		void cmdHandleGetCol(bool hasArg, std::string arg);
+		void cmdHandleAaStat();
+		void cmdHandleAaOn(bool hasArg, std::string arg);
+		int16_t rgbwQueryGearFeatures(uint8_t addr);
 
 		void stateHandleAssign(uint8_t *data, uint8_t *resultData, uint8_t &resultLength);
 		void stateHandleScanAndAddress(uint8_t *data, uint8_t *resultData, uint8_t &resultLength);
diff --git a/src/DaliModule.share.xml b/src/DaliModule.share.xml
index 007911b..fcb78b6 100644
--- a/src/DaliModule.share.xml
+++ b/src/DaliModule.share.xml
@@ -121,11 +121,12 @@
                 <TypeNumber Type="unsignedInt" minInclusive="1" maxInclusive="64" SizeInBit="7" />
               </ParameterType>
               <ParameterType Id="%AID%_PT-colorType" Name="colorType" op:headerExport="define">
-                <TypeRestriction Base="Value" SizeInBit="2">
+                <TypeRestriction Base="Value" SizeInBit="3">
                   <Enumeration Text="HSV" Value="0" Id="%ENID%" />
                   <Enumeration Text="RGB" Value="1" Id="%ENID%" />
                   <Enumeration Text="TW" Value="2" Id="%ENID%" />
                   <Enumeration Text="xyY / xy" Value="3" Id="%ENID%" op:headerName="XYY" />
+                  <Enumeration Text="RGBW" Value="4" Id="%ENID%" op:headerName="RGBW" />
                 </TypeRestriction>
               </ParameterType>
               <ParameterType Id="%AID%_PT-colorSpace" Name="colorSpace" op:headerExport="define">
@@ -134,6 +135,12 @@
                   <Enumeration Text="X/Y Koordinaten" Value="0" Id="%ENID%" op:headerName="xy" />
                 </TypeRestriction>
               </ParameterType>
+              <ParameterType Id="%AID%_PT-rgbwBri" Name="rgbwBri" op:headerExport="define">
+                <TypeRestriction Base="Value" SizeInBit="1">
+                  <Enumeration Text="Über Objekt &quot;Dimmen absolut&quot; (Farbe = nur Mischung)" Value="0" Id="%ENID%" op:headerName="object" />
+                  <Enumeration Text="Aus dem RGBW-Wert (größter Kanal = Helligkeit)" Value="1" Id="%ENID%" op:headerName="color" />
+                </TypeRestriction>
+              </ParameterType>
               <ParameterType Id="%AID%_PT-fadeTimes" Name="fadeTimes">
                 <TypeRestriction Base="Value" SizeInBit="4">
                   <Enumeration Text="Keine" Value="0" Id="%ENID%" />
@@ -570,6 +577,7 @@
               <ComObject Id="%AID%_O-%T%100003" Name="daynight" Text="Dali: Allgemein" Number="3" FunctionText="Tag/Nacht" ObjectSize="1 Bit" ReadFlag="Disabled" WriteFlag="Enabled" CommunicationFlag="Enabled" TransmitFlag="Disabled" UpdateFlag="Disabled" ReadOnInitFlag="Disabled" DatapointType="DPST-1-1" />
               <ComObject Id="%AID%_O-%T%100004" Name="onValue" Text="Dali: Allgemein" Number="4" FunctionText="Einschaltwert Tag" ObjectSize="1 Byte" ReadFlag="Disabled" WriteFlag="Enabled" CommunicationFlag="Enabled" TransmitFlag="Disabled" UpdateFlag="Disabled" ReadOnInitFlag="Disabled" DatapointType="DPST-5-1" />
               <ComObject Id="%AID%_O-%T%100005" Name="scenes" Text="Dali: Allgemein" Number="5" FunctionText="Szene" ObjectSize="1 Byte" ReadFlag="Disabled" WriteFlag="Enabled" CommunicationFlag="Enabled" TransmitFlag="Disabled" UpdateFlag="Disabled" ReadOnInitFlag="Disabled" DatapointType="DPST-18-1" />
+              <ComObject Id="%AID%_O-%T%100006" Name="broadcast_rgbw" Text="Dali: Broadcast" Number="6" FunctionText="Farbe RGBW (alle RGBW, Pegel an alle)" ObjectSize="6 Bytes" ReadFlag="Disabled" WriteFlag="Enabled" CommunicationFlag="Enabled" TransmitFlag="Disabled" UpdateFlag="Disabled" ReadOnInitFlag="Disabled" DatapointType="DPST-251-600" />
             </ComObjectTable>
             <ComObjectRefs>
               <ComObjectRef Id="%AID%_O-%T%100001_R-%T%10000101" RefId="%AID%_O-%T%100001" />
@@ -577,6 +585,7 @@
               <ComObjectRef Id="%AID%_O-%T%100003_R-%T%10000301" RefId="%AID%_O-%T%100003" />
               <ComObjectRef Id="%AID%_O-%T%100004_R-%T%10000401" RefId="%AID%_O-%T%100004" />
               <ComObjectRef Id="%AID%_O-%T%100005_R-%T%10000501" RefId="%AID%_O-%T%100005" />
+              <ComObjectRef Id="%AID%_O-%T%100006_R-%T%10000601" RefId="%AID%_O-%T%100006" />
             </ComObjectRefs>
             <Messages>
               <Message Id="%AID%_M-%TT%00001" Name="dali_error" Text="Dali Error: " />
@@ -622,6 +631,7 @@
                 
                 <ComObjectRefRef RefId="%AID%_O-%T%100001_R-%T%10000101" />
                 <ComObjectRefRef RefId="%AID%_O-%T%100002_R-%T%10000201" />
+                <ComObjectRefRef RefId="%AID%_O-%T%100006_R-%T%10000601" />
                 <ComObjectRefRef RefId="%AID%_O-%T%100003_R-%T%10000301" />
                 <ComObjectRefRef RefId="%AID%_O-%T%100005_R-%T%10000501" />
 
diff --git a/src/DaliModule.single.templ.xml b/src/DaliModule.single.templ.xml
index 4af3a03..cd2ea8e 100644
--- a/src/DaliModule.single.templ.xml
+++ b/src/DaliModule.single.templ.xml
@@ -79,7 +79,7 @@
               <Parameter Id="%AID%_P-%T%2%CC%058" Name="%C%manuoff" ParameterType="%AID%_PT-noyes" Text="Manuelles ausschalten" Value="0">
               <Memory CodeSegment="%AID%_RS-04-00000" Offset="0" BitOffset="7" />
               </Parameter>
-              <Parameter Id="%AID%_P-%T%2%CC%059" Name="%C%lockbehave" ParameterType="%AID%_PT-lock" Text="Verhalten bei Sperren" Value="0">
+              <Parameter Id="%AID%_P-%T%2%CC%059" Name="%C%lockbehave" ParameterType="%AID%_PT-lock" Text="Verhalten bei Sperre" Value="0">
               <Memory CodeSegment="%AID%_RS-04-00000" Offset="7" BitOffset="0" />
               </Parameter>
               <Parameter Id="%AID%_P-%T%2%CC%066" Name="%C%lockvalue" ParameterType="%AID%_PT-percent" Text="" Value="100">
@@ -105,7 +105,7 @@
               <Memory CodeSegment="%AID%_RS-04-00000" Offset="7" BitOffset="4" />
               </Parameter>
               <Parameter Id="%AID%_P-%T%2%CC%073" Name="%C%colorType" ParameterType="%AID%_PT-colorType" Text="Farbe ansteuern per" Value="0">
-              <Memory CodeSegment="%AID%_RS-04-00000" Offset="7" BitOffset="5" />
+              <Memory CodeSegment="%AID%_RS-04-00000" Offset="21" BitOffset="5" />
               </Parameter>
               <Parameter Id="%AID%_P-%T%2%CC%074" Name="%C%colorSpace" ParameterType="%AID%_PT-colorSpace" Text="Farbe übertragen per" Value="0">
               <Memory CodeSegment="%AID%_RS-04-00000" Offset="7" BitOffset="7" />
@@ -194,6 +194,9 @@
               <Parameter Id="%AID%_P-%T%2%CC%137" Name="%C%vendor" ParameterType="%AID%_PT-name30" Text="" Access="Read" Value="" />
               <Parameter Id="%AID%_P-%T%2%CC%138" Name="%C%physMinLevel" ParameterType="%AID%_PT-name14" Text="" Access="Read" Value="" />
               <Parameter Id="%AID%_P-%T%2%CC%139" Name="%C%articleNumber" ParameterType="%AID%_PT-name30" Text="" Access="Read" Value="" />
+              <Parameter Id="%AID%_P-%T%2%CC%140" Name="%C%rgbwBri" ParameterType="%AID%_PT-rgbwBri" Text="Helligkeit bei RGBW" Value="0">
+              <Memory CodeSegment="%AID%_RS-04-00000" Offset="7" BitOffset="5" />
+              </Parameter>
             </Parameters>
             <ParameterRefs>
               <ParameterRef RefId="%AID%_P-%T%2%CC%001" Id="%AID%_P-%T%2%CC%001_R-%T%2%CC%00101" Name="%C%deviceType" />
@@ -325,6 +328,7 @@
               <ParameterRef RefId="%AID%_P-%T%2%CC%129" Id="%AID%_P-%T%2%CC%129_R-%T%2%CC%12901" Name="%C%hcl_auto_off" />
               <ParameterRef RefId="%AID%_P-%T%2%CC%130" Id="%AID%_P-%T%2%CC%130_R-%T%2%CC%13001" Name="%C%hcl_auto_day" />
               <ParameterRef RefId="%AID%_P-%T%2%CC%131" Id="%AID%_P-%T%2%CC%131_R-%T%2%CC%13101" Name="%C%scene" />
+              <ParameterRef RefId="%AID%_P-%T%2%CC%140" Id="%AID%_P-%T%2%CC%140_R-%T%2%CC%14001" Name="%C%rgbwBri" />
             </ParameterRefs>
             <ComObjectTable>
               <ComObject Id="%AID%_O-%T%2%CC%000" Name="%C%switch" Text="A%C-1% {{0}}" Number="%K0%" FunctionText="Schalten" ObjectSize="1 Bit" ReadFlag="Disabled" WriteFlag="Enabled" CommunicationFlag="Enabled" TransmitFlag="Disabled" UpdateFlag="Disabled" ReadOnInitFlag="Disabled" DatapointType="DPST-1-1" />
@@ -379,6 +383,8 @@
               <ComObjectRef RefId="%AID%_O-%T%2%CC%007" Id="%AID%_O-%T%2%CC%007_R-%T%2%CC%00703" FunctionText="Farbtemperatur Status" DatapointType="DPST-7-600" ObjectSize="2 Bytes" TextParameterRefId="%AID%_P-%T%2%CC%002_R-%T%2%CC%00201" />
               <ComObjectRef RefId="%AID%_O-%T%2%CC%006" Id="%AID%_O-%T%2%CC%006_R-%T%2%CC%00604" FunctionText="Farbe xyY / xy" TextParameterRefId="%AID%_P-%T%2%CC%002_R-%T%2%CC%00201" />
               <ComObjectRef RefId="%AID%_O-%T%2%CC%007" Id="%AID%_O-%T%2%CC%007_R-%T%2%CC%00704" FunctionText="Farbe xyY / xy Status" TextParameterRefId="%AID%_P-%T%2%CC%002_R-%T%2%CC%00201" />
+              <ComObjectRef RefId="%AID%_O-%T%2%CC%006" Id="%AID%_O-%T%2%CC%006_R-%T%2%CC%00605" FunctionText="Farbe RGBW" DatapointType="DPST-251-600" ObjectSize="6 Bytes" TextParameterRefId="%AID%_P-%T%2%CC%002_R-%T%2%CC%00201" />
+              <ComObjectRef RefId="%AID%_O-%T%2%CC%007" Id="%AID%_O-%T%2%CC%007_R-%T%2%CC%00705" FunctionText="Farbe RGBW Status" DatapointType="DPST-251-600" ObjectSize="6 Bytes" TextParameterRefId="%AID%_P-%T%2%CC%002_R-%T%2%CC%00201" />
               <ComObjectRef RefId="%AID%_O-%T%2%CC%017" Id="%AID%_O-%T%2%CC%017_R-%T%2%CC%01701" TextParameterRefId="%AID%_P-%T%2%CC%002_R-%T%2%CC%00201" />
               <ComObjectRef RefId="%AID%_O-%T%2%CC%018" Id="%AID%_O-%T%2%CC%018_R-%T%2%CC%01801" TextParameterRefId="%AID%_P-%T%2%CC%002_R-%T%2%CC%00201" />
             </ComObjectRefs>
@@ -444,33 +450,6 @@
                       </choose>
                     </when>
                   </choose>
-                  <choose ParamRefId="%AID%_P-%T%2%CC%004_R-%T%2%CC%00401">
-                    <when test="1">
-                      <ParameterSeparator Id="%AID%_PS-nnn" Text="Treppenlicht" UIHint="Headline" Icon="timer-outline" />
-                      <ParameterRefRef RefId="%AID%_P-%T%2%CC%057_R-%T%2%CC%05701" />
-                      <ParameterRefRef RefId="%AID%_P-%T%2%CC%058_R-%T%2%CC%05801" />
-                      <ParameterRefRef RefId="%AID%_P-%T%2%CC%008_R-%T%2%CC%00801" />
-                    </when>
-                  </choose>
-                  <choose ParamRefId="%AID%_P-%T%2%CC%003_R-%T%2%CC%00301">
-                    <when test="1">
-                      <ComObjectRefRef RefId="%AID%_O-%T%2%CC%005_R-%T%2%CC%00501" />
-                      <ParameterSeparator Id="%AID%_PS-nnn" Text="Sperre" UIHint="Headline" Icon="lock-outline" />
-                      <ParameterRefRef RefId="%AID%_P-%T%2%CC%070_R-%T%2%CC%07001" />
-                      <ParameterRefRef RefId="%AID%_P-%T%2%CC%059_R-%T%2%CC%05901" />
-                      <choose ParamRefId="%AID%_P-%T%2%CC%059_R-%T%2%CC%05901">
-                        <when test="3">
-                          <ParameterRefRef RefId="%AID%_P-%T%2%CC%066_R-%T%2%CC%06601" />
-                        </when>
-                      </choose>
-                      <ParameterRefRef RefId="%AID%_P-%T%2%CC%060_R-%T%2%CC%06001" />
-                      <choose ParamRefId="%AID%_P-%T%2%CC%060_R-%T%2%CC%06001">
-                        <when test="3">
-                          <ParameterRefRef RefId="%AID%_P-%T%2%CC%067_R-%T%2%CC%06701" />
-                        </when>
-                      </choose>
-                    </when>
-                  </choose>
                   <choose ParamRefId="%AID%_P-%T%2%CC%005_R-%T%2%CC%00501">
                     <when test="1">
                       <ComObjectRefRef RefId="%AID%_O-%T%2%CC%019_R-%T%2%CC%01901" />
@@ -518,6 +497,21 @@
                           <ComObjectRefRef RefId="%AID%_O-%T%2%CC%006_R-%T%2%CC%00604" />
                           <ComObjectRefRef RefId="%AID%_O-%T%2%CC%007_R-%T%2%CC%00704" />
                         </when>
+                        <when test="4">
+                          <choose ParamRefId="%AID%_P-%T%2%CC%004_R-%T%2%CC%00401">
+                            <when test="1">
+                              <ParameterSeparator Id="%AID%_PS-nnn" Text="Diese Konfiguration ist nicht zulässig. RGBW kann nicht mit der Betriebsart Treppenlicht verwendet werden." UIHint="Error" />
+                            </when>
+                          </choose>
+                          <ParameterRefRef RefId="%AID%_P-%T%2%CC%140_R-%T%2%CC%14001" />
+                          <choose ParamRefId="%AID%_P-%T%2%CC%140_R-%T%2%CC%14001">
+                            <when test="1">
+                              <ParameterSeparator Id="%AID%_PS-nnn" Text="Der größte Kanal des RGBW-Werts ist die Helligkeit (z. B. Home Assistant ohne Helligkeitsadresse). Das Objekt &quot;Dimmen absolut&quot; stellt den Pegel weiterhin direkt, der RGBW-Status passt sich an." UIHint="Information" />
+                            </when>
+                          </choose>
+                          <ComObjectRefRef RefId="%AID%_O-%T%2%CC%006_R-%T%2%CC%00605" />
+                          <ComObjectRefRef RefId="%AID%_O-%T%2%CC%007_R-%T%2%CC%00705" />
+                        </when>
                       </choose>
                       <choose ParamRefId="%AID%_P-%T%2%CC%074_R-%T%2%CC%07401">
                         <when test="!=0">
@@ -530,6 +524,33 @@
                       </choose>
                     </when>
                   </choose>
+                  <choose ParamRefId="%AID%_P-%T%2%CC%004_R-%T%2%CC%00401">
+                    <when test="1">
+                      <ParameterSeparator Id="%AID%_PS-nnn" Text="Treppenlicht" UIHint="Headline" Icon="timer-outline" />
+                      <ParameterRefRef RefId="%AID%_P-%T%2%CC%057_R-%T%2%CC%05701" />
+                      <ParameterRefRef RefId="%AID%_P-%T%2%CC%058_R-%T%2%CC%05801" />
+                      <ParameterRefRef RefId="%AID%_P-%T%2%CC%008_R-%T%2%CC%00801" />
+                    </when>
+                  </choose>
+                  <choose ParamRefId="%AID%_P-%T%2%CC%003_R-%T%2%CC%00301">
+                    <when test="1">
+                      <ComObjectRefRef RefId="%AID%_O-%T%2%CC%005_R-%T%2%CC%00501" />
+                      <ParameterSeparator Id="%AID%_PS-nnn" Text="Sperre" UIHint="Headline" Icon="lock-outline" />
+                      <ParameterRefRef RefId="%AID%_P-%T%2%CC%070_R-%T%2%CC%07001" />
+                      <ParameterRefRef RefId="%AID%_P-%T%2%CC%059_R-%T%2%CC%05901" />
+                      <choose ParamRefId="%AID%_P-%T%2%CC%059_R-%T%2%CC%05901">
+                        <when test="3">
+                          <ParameterRefRef RefId="%AID%_P-%T%2%CC%066_R-%T%2%CC%06601" />
+                        </when>
+                      </choose>
+                      <ParameterRefRef RefId="%AID%_P-%T%2%CC%060_R-%T%2%CC%06001" />
+                      <choose ParamRefId="%AID%_P-%T%2%CC%060_R-%T%2%CC%06001">
+                        <when test="3">
+                          <ParameterRefRef RefId="%AID%_P-%T%2%CC%067_R-%T%2%CC%06701" />
+                        </when>
+                      </choose>
+                    </when>
+                  </choose>
                   <choose ParamRefId="%AID%_P-4100008_R-410000801">
                     <when test="1">
                       <ParameterSeparator Id="%AID%_PS-nnn" Text="" />
@@ -677,22 +698,22 @@
                           <ParameterSeparator Id="%AID%_PS-nnn" Text="13" Cell="1,15" />
                           <ParameterSeparator Id="%AID%_PS-nnn" Text="14" Cell="1,16" />
                           <ParameterSeparator Id="%AID%_PS-nnn" Text="15" Cell="1,17" />
-                          <ParameterRefRef RefId="%AID%_P-%T%2%CC%009_R-%T%2%CC%00901" Cell="2,2" />
-                          <ParameterRefRef RefId="%AID%_P-%T%2%CC%010_R-%T%2%CC%01001" Cell="2,3" />
-                          <ParameterRefRef RefId="%AID%_P-%T%2%CC%011_R-%T%2%CC%01101" Cell="2,4" />
-                          <ParameterRefRef RefId="%AID%_P-%T%2%CC%012_R-%T%2%CC%01201" Cell="2,5" />
-                          <ParameterRefRef RefId="%AID%_P-%T%2%CC%013_R-%T%2%CC%01301" Cell="2,6" />
-                          <ParameterRefRef RefId="%AID%_P-%T%2%CC%014_R-%T%2%CC%01401" Cell="2,7" />
-                          <ParameterRefRef RefId="%AID%_P-%T%2%CC%015_R-%T%2%CC%01501" Cell="2,8" />
-                          <ParameterRefRef RefId="%AID%_P-%T%2%CC%016_R-%T%2%CC%01601" Cell="2,9" />
-                          <ParameterRefRef RefId="%AID%_P-%T%2%CC%017_R-%T%2%CC%01701" Cell="2,10" />
-                          <ParameterRefRef RefId="%AID%_P-%T%2%CC%018_R-%T%2%CC%01801" Cell="2,11" />
-                          <ParameterRefRef RefId="%AID%_P-%T%2%CC%019_R-%T%2%CC%01901" Cell="2,12" />
-                          <ParameterRefRef RefId="%AID%_P-%T%2%CC%020_R-%T%2%CC%02001" Cell="2,13" />
-                          <ParameterRefRef RefId="%AID%_P-%T%2%CC%021_R-%T%2%CC%02101" Cell="2,14" />
-                          <ParameterRefRef RefId="%AID%_P-%T%2%CC%022_R-%T%2%CC%02201" Cell="2,15" />
-                          <ParameterRefRef RefId="%AID%_P-%T%2%CC%023_R-%T%2%CC%02301" Cell="2,16" />
-                          <ParameterRefRef RefId="%AID%_P-%T%2%CC%024_R-%T%2%CC%02401" Cell="2,17" />
+                          <ParameterRefRef RefId="%AID%_P-%T%2%CC%009_R-%T%2%CC%00901" HelpContext="DGW-Gruppe-Farbtyp" Cell="2,2" />
+                          <ParameterRefRef RefId="%AID%_P-%T%2%CC%010_R-%T%2%CC%01001" HelpContext="DGW-Gruppe-Farbtyp" Cell="2,3" />
+                          <ParameterRefRef RefId="%AID%_P-%T%2%CC%011_R-%T%2%CC%01101" HelpContext="DGW-Gruppe-Farbtyp" Cell="2,4" />
+                          <ParameterRefRef RefId="%AID%_P-%T%2%CC%012_R-%T%2%CC%01201" HelpContext="DGW-Gruppe-Farbtyp" Cell="2,5" />
+                          <ParameterRefRef RefId="%AID%_P-%T%2%CC%013_R-%T%2%CC%01301" HelpContext="DGW-Gruppe-Farbtyp" Cell="2,6" />
+                          <ParameterRefRef RefId="%AID%_P-%T%2%CC%014_R-%T%2%CC%01401" HelpContext="DGW-Gruppe-Farbtyp" Cell="2,7" />
+                          <ParameterRefRef RefId="%AID%_P-%T%2%CC%015_R-%T%2%CC%01501" HelpContext="DGW-Gruppe-Farbtyp" Cell="2,8" />
+                          <ParameterRefRef RefId="%AID%_P-%T%2%CC%016_R-%T%2%CC%01601" HelpContext="DGW-Gruppe-Farbtyp" Cell="2,9" />
+                          <ParameterRefRef RefId="%AID%_P-%T%2%CC%017_R-%T%2%CC%01701" HelpContext="DGW-Gruppe-Farbtyp" Cell="2,10" />
+                          <ParameterRefRef RefId="%AID%_P-%T%2%CC%018_R-%T%2%CC%01801" HelpContext="DGW-Gruppe-Farbtyp" Cell="2,11" />
+                          <ParameterRefRef RefId="%AID%_P-%T%2%CC%019_R-%T%2%CC%01901" HelpContext="DGW-Gruppe-Farbtyp" Cell="2,12" />
+                          <ParameterRefRef RefId="%AID%_P-%T%2%CC%020_R-%T%2%CC%02001" HelpContext="DGW-Gruppe-Farbtyp" Cell="2,13" />
+                          <ParameterRefRef RefId="%AID%_P-%T%2%CC%021_R-%T%2%CC%02101" HelpContext="DGW-Gruppe-Farbtyp" Cell="2,14" />
+                          <ParameterRefRef RefId="%AID%_P-%T%2%CC%022_R-%T%2%CC%02201" HelpContext="DGW-Gruppe-Farbtyp" Cell="2,15" />
+                          <ParameterRefRef RefId="%AID%_P-%T%2%CC%023_R-%T%2%CC%02301" HelpContext="DGW-Gruppe-Farbtyp" Cell="2,16" />
+                          <ParameterRefRef RefId="%AID%_P-%T%2%CC%024_R-%T%2%CC%02401" HelpContext="DGW-Gruppe-Farbtyp" Cell="2,17" />
                         </ParameterBlock>
                         <ParameterSeparator Id="%AID%_PS-nnn" Text="" />
                         <ParameterSeparator Id="%AID%_PS-nnn" Text="Szenen" UIHint="Headline" Icon="counter-custom" />
@@ -727,7 +748,7 @@
                           <choose ParamRefId="%AID%_P-%T%2%CC%001_R-%T%2%CC%00101">
                             <when test="9">
                               <choose ParamRefId="%AID%_P-%T%2%CC%073_R-%T%2%CC%07301">
-                                <when test="0 1 3">
+                                <when test="0 1 3 4">
                                   <ParameterSeparator Id="%AID%_PS-nnn" Text="Farbe" UIHint="Headline" Cell="1,4" />
                                 </when>
                                 <when test="2">
@@ -744,7 +765,7 @@
                               <choose ParamRefId="%AID%_P-%T%2%CC%001_R-%T%2%CC%00101">
                                 <when test="9">
                                   <choose ParamRefId="%AID%_P-%T%2%CC%073_R-%T%2%CC%07301">
-                                    <when test="0 1 3">
+                                    <when test="0 1 3 4">
                                       <ParameterRefRef RefId="%AID%_P-%T%2%CC%090_R-%T%2%CC%09001" Cell="2,4" />
                                     </when>
                                     <when test="2">
@@ -763,7 +784,7 @@
                               <choose ParamRefId="%AID%_P-%T%2%CC%001_R-%T%2%CC%00101">
                                 <when test="9">
                                   <choose ParamRefId="%AID%_P-%T%2%CC%073_R-%T%2%CC%07301">
-                                    <when test="0 1 3">
+                                    <when test="0 1 3 4">
                                       <ParameterRefRef RefId="%AID%_P-%T%2%CC%092_R-%T%2%CC%09201" Cell="3,4" />
                                     </when>
                                     <when test="2">
@@ -782,7 +803,7 @@
                               <choose ParamRefId="%AID%_P-%T%2%CC%001_R-%T%2%CC%00101">
                                 <when test="9">
                                   <choose ParamRefId="%AID%_P-%T%2%CC%073_R-%T%2%CC%07301">
-                                    <when test="0 1 3">
+                                    <when test="0 1 3 4">
                                       <ParameterRefRef RefId="%AID%_P-%T%2%CC%094_R-%T%2%CC%09401" Cell="4,4" />
                                     </when>
                                     <when test="2">
@@ -801,7 +822,7 @@
                               <choose ParamRefId="%AID%_P-%T%2%CC%001_R-%T%2%CC%00101">
                                 <when test="9">
                                   <choose ParamRefId="%AID%_P-%T%2%CC%073_R-%T%2%CC%07301">
-                                    <when test="0 1 3">
+                                    <when test="0 1 3 4">
                                       <ParameterRefRef RefId="%AID%_P-%T%2%CC%096_R-%T%2%CC%09601" Cell="5,4" />
                                     </when>
                                     <when test="2">
@@ -820,7 +841,7 @@
                               <choose ParamRefId="%AID%_P-%T%2%CC%001_R-%T%2%CC%00101">
                                 <when test="9">
                                   <choose ParamRefId="%AID%_P-%T%2%CC%073_R-%T%2%CC%07301">
-                                    <when test="0 1 3">
+                                    <when test="0 1 3 4">
                                       <ParameterRefRef RefId="%AID%_P-%T%2%CC%098_R-%T%2%CC%09801" Cell="6,4" />
                                     </when>
                                     <when test="2">
@@ -839,7 +860,7 @@
                               <choose ParamRefId="%AID%_P-%T%2%CC%001_R-%T%2%CC%00101">
                                 <when test="9">
                                   <choose ParamRefId="%AID%_P-%T%2%CC%073_R-%T%2%CC%07301">
-                                    <when test="0 1 3">
+                                    <when test="0 1 3 4">
                                       <ParameterRefRef RefId="%AID%_P-%T%2%CC%100_R-%T%2%CC%10001" Cell="7,4" />
                                     </when>
                                     <when test="2">
@@ -858,7 +879,7 @@
                               <choose ParamRefId="%AID%_P-%T%2%CC%001_R-%T%2%CC%00101">
                                 <when test="9">
                                   <choose ParamRefId="%AID%_P-%T%2%CC%073_R-%T%2%CC%07301">
-                                    <when test="0 1 3">
+                                    <when test="0 1 3 4">
                                       <ParameterRefRef RefId="%AID%_P-%T%2%CC%102_R-%T%2%CC%10201" Cell="8,4" />
                                     </when>
                                     <when test="2">
@@ -877,7 +898,7 @@
                               <choose ParamRefId="%AID%_P-%T%2%CC%001_R-%T%2%CC%00101">
                                 <when test="9">
                                   <choose ParamRefId="%AID%_P-%T%2%CC%073_R-%T%2%CC%07301">
-                                    <when test="0 1 3">
+                                    <when test="0 1 3 4">
                                       <ParameterRefRef RefId="%AID%_P-%T%2%CC%104_R-%T%2%CC%10401" Cell="9,4" />
                                     </when>
                                     <when test="2">
@@ -896,7 +917,7 @@
                               <choose ParamRefId="%AID%_P-%T%2%CC%001_R-%T%2%CC%00101">
                                 <when test="9">
                                   <choose ParamRefId="%AID%_P-%T%2%CC%073_R-%T%2%CC%07301">
-                                    <when test="0 1 3">
+                                    <when test="0 1 3 4">
                                       <ParameterRefRef RefId="%AID%_P-%T%2%CC%106_R-%T%2%CC%10601" Cell="10,4" />
                                     </when>
                                     <when test="2">
@@ -915,7 +936,7 @@
                               <choose ParamRefId="%AID%_P-%T%2%CC%001_R-%T%2%CC%00101">
                                 <when test="9">
                                   <choose ParamRefId="%AID%_P-%T%2%CC%073_R-%T%2%CC%07301">
-                                    <when test="0 1 3">
+                                    <when test="0 1 3 4">
                                       <ParameterRefRef RefId="%AID%_P-%T%2%CC%108_R-%T%2%CC%10801" Cell="11,4" />
                                     </when>
                                     <when test="2">
@@ -934,7 +955,7 @@
                               <choose ParamRefId="%AID%_P-%T%2%CC%001_R-%T%2%CC%00101">
                                 <when test="9">
                                   <choose ParamRefId="%AID%_P-%T%2%CC%073_R-%T%2%CC%07301">
-                                    <when test="0 1 3">
+                                    <when test="0 1 3 4">
                                       <ParameterRefRef RefId="%AID%_P-%T%2%CC%110_R-%T%2%CC%11001" Cell="12,4" />
                                     </when>
                                     <when test="2">
@@ -953,7 +974,7 @@
                               <choose ParamRefId="%AID%_P-%T%2%CC%001_R-%T%2%CC%00101">
                                 <when test="9">
                                   <choose ParamRefId="%AID%_P-%T%2%CC%073_R-%T%2%CC%07301">
-                                    <when test="0 1 3">
+                                    <when test="0 1 3 4">
                                       <ParameterRefRef RefId="%AID%_P-%T%2%CC%112_R-%T%2%CC%11201" Cell="13,4" />
                                     </when>
                                     <when test="2">
@@ -972,7 +993,7 @@
                               <choose ParamRefId="%AID%_P-%T%2%CC%001_R-%T%2%CC%00101">
                                 <when test="9">
                                   <choose ParamRefId="%AID%_P-%T%2%CC%073_R-%T%2%CC%07301">
-                                    <when test="0 1 3">
+                                    <when test="0 1 3 4">
                                       <ParameterRefRef RefId="%AID%_P-%T%2%CC%114_R-%T%2%CC%11401" Cell="14,4" />
                                     </when>
                                     <when test="2">
@@ -991,7 +1012,7 @@
                               <choose ParamRefId="%AID%_P-%T%2%CC%001_R-%T%2%CC%00101">
                                 <when test="9">
                                   <choose ParamRefId="%AID%_P-%T%2%CC%073_R-%T%2%CC%07301">
-                                    <when test="0 1 3">
+                                    <when test="0 1 3 4">
                                       <ParameterRefRef RefId="%AID%_P-%T%2%CC%116_R-%T%2%CC%11601" Cell="15,4" />
                                     </when>
                                     <when test="2">
@@ -1010,7 +1031,7 @@
                               <choose ParamRefId="%AID%_P-%T%2%CC%001_R-%T%2%CC%00101">
                                 <when test="9">
                                   <choose ParamRefId="%AID%_P-%T%2%CC%073_R-%T%2%CC%07301">
-                                    <when test="0 1 3">
+                                    <when test="0 1 3 4">
                                       <ParameterRefRef RefId="%AID%_P-%T%2%CC%118_R-%T%2%CC%11801" Cell="16,4" />
                                     </when>
                                     <when test="2">
@@ -1029,7 +1050,7 @@
                               <choose ParamRefId="%AID%_P-%T%2%CC%001_R-%T%2%CC%00101">
                                 <when test="9">
                                   <choose ParamRefId="%AID%_P-%T%2%CC%073_R-%T%2%CC%07301">
-                                    <when test="0 1 3">
+                                    <when test="0 1 3 4">
                                       <ParameterRefRef RefId="%AID%_P-%T%2%CC%120_R-%T%2%CC%12001" Cell="17,4" />
                                     </when>
                                     <when test="2">
diff --git a/src/RgbwHelper.h b/src/RgbwHelper.h
new file mode 100644
index 0000000..8368958
--- /dev/null
+++ b/src/RgbwHelper.h
@@ -0,0 +1,150 @@
+#pragma once
+#include <stdint.h>
+
+/*
+ * Helper functions for KNX DPT 251.600 (DPT_Colour_RGBW) and the translation to DALI DT8.
+ *
+ * Telegram (6 bytes). The field order follows the definition in knx_master.xml (MSB first):
+ *   Byte 0: red    (0..255, the ETS shows 0..100 %)
+ *   Byte 1: green
+ *   Byte 2: blue
+ *   Byte 3: white
+ *   Byte 4: reserved (0x00)
+ *   Byte 5: bits 7..4 reserved, bit 3 = mR, bit 2 = mG, bit 1 = mB, bit 0 = mW  (1 = value valid)
+ *
+ * Deliberately without dependencies on Arduino or the KNX stack, so that the logic can be tested on a PC
+ * (test/test_rgbw_helper.cpp).
+ */
+namespace RgbwHelper
+{
+    constexpr uint8_t DataLength = 6;
+
+    constexpr uint8_t ValidRed = 0x08;
+    constexpr uint8_t ValidGreen = 0x04;
+    constexpr uint8_t ValidBlue = 0x02;
+    constexpr uint8_t ValidWhite = 0x01;
+    constexpr uint8_t ValidAll = 0x0F;
+
+    /*
+     * Takes over only the channels marked as valid in the telegram into color[0..3] (R, G, B, W).
+     * Channels that are not marked keep their previous value.
+     * Returns the validity mask (lower 4 bits). 0 = the telegram changes nothing.
+     */
+    inline uint8_t decode(const uint8_t *data, uint8_t *color)
+    {
+        const uint8_t valid = data[5] & ValidAll;
+        if (valid & ValidRed)
+            color[0] = data[0];
+        if (valid & ValidGreen)
+            color[1] = data[1];
+        if (valid & ValidBlue)
+            color[2] = data[2];
+        if (valid & ValidWhite)
+            color[3] = data[3];
+        return valid;
+    }
+
+    /*
+     * true if all four channels (R, G, B, W) are 0. This counts as "off".
+     */
+    inline bool isOff(const uint8_t *color)
+    {
+        return color[0] == 0 && color[1] == 0 && color[2] == 0 && color[3] == 0;
+    }
+
+    /*
+     * Writes color[0..3] as a 6-byte telegram (e.g. for the status object). All channels are marked as valid.
+     */
+    inline void encode(const uint8_t *color, uint8_t *data)
+    {
+        data[0] = color[0];
+        data[1] = color[1];
+        data[2] = color[2];
+        data[3] = color[3];
+        data[4] = 0x00;
+        data[5] = ValidAll;
+    }
+
+    /*
+     * DALI level: for DT8, 255 means "MASK" (= do not change this channel), 254 is the maximum.
+     */
+    inline uint8_t daliLevel(uint8_t value)
+    {
+        return value == 255 ? 254 : value;
+    }
+
+    /*
+     * Reverse of daliLevel(): DALI level (254 = maximum) -> KNX value (255 = 100 %).
+     */
+    inline uint8_t knxFromDaliLevel(uint8_t level)
+    {
+        return level == 254 ? 255 : level;
+    }
+
+    /*
+     * Color from the four report values (R, G, B, W) of the driver (QUERY_COLOUR_VALUE, selectors 233-236).
+     * Usable only if no value is 255 (MASK = unknown) and at least one channel is lit: a driver that reports
+     * only zeros has no color (yet), and a color of all zeros would be "off".
+     * Returns true and writes color[0..3] if the color can be taken over. Currently used only by the host test,
+     * kept for a later color query of the driver.
+     */
+    inline bool colorFromDriver(const uint8_t *report, uint8_t *color)
+    {
+        for (uint8_t i = 0; i < 4; i++)
+            if (report[i] == 255)
+                return false;
+        if (report[0] == 0 && report[1] == 0 && report[2] == 0 && report[3] == 0)
+            return false;
+        for (uint8_t i = 0; i < 4; i++)
+            color[i] = knxFromDaliLevel(report[i]);
+        return true;
+    }
+
+    /*
+     * Brightness from the RGBW value ("slider" mode): the largest channel is the brightness (255 = 100 %), the ratio
+     * of the channels to each other is the color mix. The DA4-M ignores the amplitude of color values (it
+     * normalises), so the brightness has to be sent as an own level.
+     */
+    inline uint8_t maxChannel(const uint8_t *color)
+    {
+        uint8_t m = color[0];
+        for (uint8_t i = 1; i < 4; i++)
+            if (color[i] > m)
+                m = color[i];
+        return m;
+    }
+
+    /*
+     * Color mix: color scaled so that the largest channel is 255 (all 0 stays 0).
+     */
+    inline void normalise(const uint8_t *color, uint8_t *mix)
+    {
+        const uint8_t m = maxChannel(color);
+        for (uint8_t i = 0; i < 4; i++)
+            mix[i] = m == 0 ? 0 : (uint8_t)(((uint16_t)color[i] * 255 + m / 2) / m);
+    }
+
+    /*
+     * Reverse: scale the color mix (largest channel 255) to the amplitude amp (= largest channel).
+     */
+    inline void scale(const uint8_t *mix, uint8_t amp, uint8_t *color)
+    {
+        for (uint8_t i = 0; i < 4; i++)
+            color[i] = (uint8_t)(((uint16_t)mix[i] * amp + 127) / 255);
+    }
+
+    // Amplitude (0..255) <-> brightness in percent (0..100, linear)
+    inline float percentFromAmplitude(uint8_t amp)
+    {
+        return amp * 100.0f / 255.0f;
+    }
+
+    inline uint8_t amplitudeFromPercent(float percent)
+    {
+        if (percent <= 0.0f)
+            return 0;
+        if (percent >= 100.0f)
+            return 255;
+        return (uint8_t)(percent * 2.55f + 0.5f);
+    }
+}
diff --git a/test/test_rgbw_helper.cpp b/test/test_rgbw_helper.cpp
new file mode 100644
index 0000000..d2fff00
--- /dev/null
+++ b/test/test_rgbw_helper.cpp
@@ -0,0 +1,136 @@
+#include <stdlib.h>
+// Host test for src/RgbwHelper.h (no Arduino/KNX needed):
+//   g++ -std=c++11 -Wall -Isrc test/test_rgbw_helper.cpp -o /tmp/test_rgbw && /tmp/test_rgbw
+#include <cstdio>
+#include <cstring>
+#include "RgbwHelper.h"
+
+static int failures = 0;
+#define CHECK(c) do { if (!(c)) { printf("FAIL line %d: %s\n", __LINE__, #c); failures++; } } while (0)
+
+int main()
+{
+    uint8_t color[4] = {1, 2, 3, 4};
+
+    // all channels valid
+    { uint8_t d[6] = {10, 20, 30, 40, 0, 0x0F};
+      CHECK(RgbwHelper::decode(d, color) == 0x0F);
+      CHECK(color[0] == 10 && color[1] == 20 && color[2] == 30 && color[3] == 40); }
+
+    // only white valid -> RGB untouched
+    { uint8_t d[6] = {99, 99, 99, 200, 0, 0x01};
+      CHECK(RgbwHelper::decode(d, color) == 0x01);
+      CHECK(color[0] == 10 && color[1] == 20 && color[2] == 30 && color[3] == 200); }
+
+    // only red valid
+    { uint8_t d[6] = {77, 99, 99, 99, 0, 0x08};
+      CHECK(RgbwHelper::decode(d, color) == 0x08);
+      CHECK(color[0] == 77 && color[1] == 20 && color[2] == 30 && color[3] == 200); }
+
+    // only green + blue valid
+    { uint8_t d[6] = {99, 5, 6, 99, 0, 0x06};
+      CHECK(RgbwHelper::decode(d, color) == 0x06);
+      CHECK(color[0] == 77 && color[1] == 5 && color[2] == 6 && color[3] == 200); }
+
+    // nothing valid -> nothing changes
+    { uint8_t before[4]; memcpy(before, color, 4);
+      uint8_t d[6] = {1, 1, 1, 1, 0, 0x00};
+      CHECK(RgbwHelper::decode(d, color) == 0);
+      CHECK(memcmp(before, color, 4) == 0); }
+
+    // reserved upper bits of byte 5 are ignored
+    { uint8_t d[6] = {1, 2, 3, 4, 0, 0xF0};
+      CHECK(RgbwHelper::decode(d, color) == 0); }
+
+    // encode
+    { uint8_t c[4] = {1, 2, 3, 4}; uint8_t d[6];
+      RgbwHelper::encode(c, d);
+      const uint8_t exp[6] = {1, 2, 3, 4, 0, 0x0F};
+      CHECK(memcmp(d, exp, 6) == 0); }
+
+    // isOff: only true when R, G, B and W are all 0
+    { uint8_t z[4] = {0, 0, 0, 0}; CHECK(RgbwHelper::isOff(z)); }
+    { uint8_t w[4] = {0, 0, 0, 1}; CHECK(!RgbwHelper::isOff(w)); }
+    { uint8_t r[4] = {1, 0, 0, 0}; CHECK(!RgbwHelper::isOff(r)); }
+
+    // all channels 0 in the telegram -> "off", but a partial 0 (only white) is not "off" while RGB is set
+    { uint8_t c[4] = {10, 0, 0, 50}; uint8_t d[6] = {0, 0, 0, 0, 0, 0x01};
+      RgbwHelper::decode(d, c);
+      CHECK(!RgbwHelper::isOff(c)); }
+    { uint8_t c[4] = {0, 0, 0, 50}; uint8_t d[6] = {0, 0, 0, 0, 0, 0x01};
+      RgbwHelper::decode(d, c);
+      CHECK(RgbwHelper::isOff(c)); }
+
+    // DALI level: 255 is MASK
+    CHECK(RgbwHelper::daliLevel(255) == 254);
+    CHECK(RgbwHelper::daliLevel(254) == 254);
+    CHECK(RgbwHelper::daliLevel(0) == 0);
+    CHECK(RgbwHelper::knxFromDaliLevel(254) == 255);
+    CHECK(RgbwHelper::knxFromDaliLevel(128) == 128);
+    CHECK(RgbwHelper::knxFromDaliLevel(0) == 0);
+
+    // color from the driver report values (R, G, B, W; 255 = MASK = unknown)
+    { const uint8_t rep[4] = {0, 0, 254, 0}; uint8_t c[4] = {9, 9, 9, 9};
+      CHECK(RgbwHelper::colorFromDriver(rep, c));
+      CHECK(c[0] == 0 && c[1] == 0 && c[2] == 255 && c[3] == 0); }
+    { const uint8_t rep[4] = {254, 0, 0, 254}; uint8_t c[4];
+      CHECK(RgbwHelper::colorFromDriver(rep, c));
+      CHECK(c[0] == 255 && c[1] == 0 && c[2] == 0 && c[3] == 255); }
+    { const uint8_t rep[4] = {0, 0, 0, 0}; uint8_t c[4] = {7, 7, 7, 7};
+      CHECK(!RgbwHelper::colorFromDriver(rep, c));
+      CHECK(c[0] == 7 && c[3] == 7); }                // unchanged
+    { const uint8_t rep[4] = {255, 255, 255, 255}; uint8_t c[4] = {7, 7, 7, 7};
+      CHECK(!RgbwHelper::colorFromDriver(rep, c)); }
+    { const uint8_t rep[4] = {0, 0, 254, 255}; uint8_t c[4];
+      CHECK(!RgbwHelper::colorFromDriver(rep, c)); } // one MASK is enough to reject
+
+    // slider mode: brightness = largest channel, color = ratio
+    { const uint8_t c[4] = {128, 0, 0, 128}; CHECK(RgbwHelper::maxChannel(c) == 128); }
+    { const uint8_t c[4] = {0, 0, 0, 0};     CHECK(RgbwHelper::maxChannel(c) == 0); }
+    { const uint8_t c[4] = {5, 0, 0, 5}; uint8_t m[4];
+      RgbwHelper::normalise(c, m);
+      CHECK(m[0] == 255 && m[1] == 0 && m[2] == 0 && m[3] == 255); }
+    { const uint8_t c[4] = {241, 0, 13, 241}; uint8_t m[4];
+      RgbwHelper::normalise(c, m);
+      CHECK(m[0] == 255 && m[1] == 0 && m[2] == 14 && m[3] == 255); }
+    { const uint8_t c[4] = {0, 0, 0, 0}; uint8_t m[4] = {9, 9, 9, 9};
+      RgbwHelper::normalise(c, m);
+      CHECK(RgbwHelper::isOff(m)); }
+    { const uint8_t m[4] = {255, 0, 0, 255}; uint8_t c[4];
+      RgbwHelper::scale(m, 128, c);
+      CHECK(c[0] == 128 && c[1] == 0 && c[2] == 0 && c[3] == 128);
+      RgbwHelper::scale(m, 255, c);
+      CHECK(c[0] == 255 && c[3] == 255);
+      RgbwHelper::scale(m, 5, c);
+      CHECK(c[0] == 5 && c[3] == 5); }
+    { const uint8_t m[4] = {255, 102, 0, 51}; uint8_t c[4];
+      RgbwHelper::scale(m, 5, c);
+      CHECK(c[0] == 5 && c[1] == 2 && c[2] == 0 && c[3] == 1); }
+    // round trip color -> mix -> same amplitude gives the color back (within 1)
+    for (int a = 1; a < 256; a++)
+    {
+        const uint8_t c[4] = {(uint8_t)a, (uint8_t)(a / 3), 0, (uint8_t)(a / 2)};
+        uint8_t m[4], b[4];
+        RgbwHelper::normalise(c, m);
+        RgbwHelper::scale(m, RgbwHelper::maxChannel(c), b);
+        for (int i = 0; i < 4; i++)
+            CHECK(abs((int)b[i] - (int)c[i]) <= 1);
+        CHECK(RgbwHelper::maxChannel(m) == 255);
+    }
+    CHECK(RgbwHelper::amplitudeFromPercent(0) == 0);
+    CHECK(RgbwHelper::amplitudeFromPercent(100) == 255);
+    CHECK(RgbwHelper::amplitudeFromPercent(50) == 128);
+    CHECK(RgbwHelper::amplitudeFromPercent(0.1f) == 0 || RgbwHelper::amplitudeFromPercent(0.1f) == 1);
+    CHECK(RgbwHelper::percentFromAmplitude(255) > 99.99f && RgbwHelper::percentFromAmplitude(255) < 100.01f);
+    CHECK(RgbwHelper::percentFromAmplitude(0) == 0.0f);
+    for (int a = 0; a < 256; a++)
+        CHECK(RgbwHelper::amplitudeFromPercent(RgbwHelper::percentFromAmplitude(a)) == a);
+
+    // group: decode on an all-0 base gives a complete color, channels that are not valid stay 0
+    { uint8_t d[6] = {99, 99, 200, 99, 0, 0x02}; uint8_t c[4] = {0, 0, 0, 0};
+      CHECK(RgbwHelper::decode(d, c) == 0x02);
+      CHECK(c[0] == 0 && c[1] == 0 && c[2] == 200 && c[3] == 0); }
+
+    printf(failures ? "%d FAILED\n" : "all tests ok\n", failures);
+    return failures ? 1 : 0;
+}
```
