# NoxCtrL – Community-Download

Hier steht das NoxCtrL-Nachbau-Quellpaket zum Download bereit. Es enthält
Firmwarequellen und die vorhandenen Hardwareunterlagen für den eigenständigen
Nachbau. Projektwebsite: [www.noxctrl.com](https://www.noxctrl.com).

## Download

- [Aktuelles Nachbau-Quellpaket als ZIP](https://github.com/noxctrl-system/noxctrl-community/releases/latest/download/NoxCtrL-Nachbaupaket.zip)
- [SHA-256-Prüfsumme des ZIPs](https://github.com/noxctrl-system/noxctrl-community/releases/latest/download/SHA256SUMS.txt)
- [Releasebeschreibung und Versionshistorie](https://github.com/noxctrl-system/noxctrl-community/releases)

Die aktuelle ZIP-Datei ist **7.225.985 Bytes** groß. Die passende Prüfsumme steht
in der oben verlinkten `SHA256SUMS.txt`.

Bitte das benannte **NoxCtrL-Nachbaupaket.zip** aus den Release-Dateien verwenden.
Die von GitHub zusätzlich erzeugten „Source code“-Archive enthalten nur den
Stand dieses Download-Repositorys. Im Nachbaupaket liegt eine weitere
`SHA256SUMS.txt` zur Prüfung seiner einzelnen Dateien.

## Paketstand 30. November 2026

| Modul | Enthaltener Firmwarequellstand |
| --- | --- |
| NOS | `Nos-8.3.0-w63` |
| Box | `BOX-5.9-w63` |
| NoxHub | `NoxHub-Govee-6.3.1` |

Die Firmwarequellen gehören zum geprüften Stand für NoxCtrL 6.3, Build 5.
Die enthaltene Govee-Anleitung ist mit App 6.3, Build 6, und Hub-Firmware 6.3.1
abgeglichen. Die iPhone-/iPad-App wird separat über Apple bereitgestellt.

Die aktualisierte Paketfassung ergänzt Aufbau- und BOM-Hinweise zum
ESP32-Referenzboard und zum einfachen Hub sowie einen Verweis zum Gehäusedruck.
Der vom Entwickler verwendete Miuzei-Schrankenservo ist mit Produktlink,
5-V-Versorgung und der benötigten Menge von zwei Servos pro Box dokumentiert.
Die Firmwarequellen sind dabei unverändert geblieben.

Enthalten sind:

- Arduino-Quellcode für NOS, Box und NoxHub sowie Build- und Uploadanleitung.
- NOS-/Box-Schaltplan, KiCad-Projekt, historischer Gerbersatz und Stückliste.
- Beschriftete Materialleisten für NOS und Box als 3MF-Druckprojekt und
  STEP-Datei.
- Govee-Einrichtungsanleitung, Sicherheitshinweise und vollständige Lizenztexte.

Das Paket enthält keine fertigen Flash-Binärdateien, keine Webapp und keine
iPhone-/iPad-App-Dateien oder App-Quellen.

## Vor dem Nachbau

**Referenzboard ist das ELEGOO ESP32 Devkit Module mit USB-C, CP2102 und
30 Pins (2 × 15), klassischer ESP32 mit 4 MB Flash.** Verdrahtung und
Platinenaufbau sind darauf ausgelegt. Andere ESP32-Boards können trotz
mechanischer Passung eine andere Pinbelegung haben. Versorgungspins,
GPIO-Zuordnung und Einbaurichtung vor dem Einsetzen abgleichen. Das
Arduino-Boardprofil „ESP32 Dev Module“ allein bestätigt keine Austauschbarkeit.

**Für den aktuellen NoxHub genügen das passende ESP32-Board, Hub-Firmware und
geeignete USB-Stromversorgung.** Eine zusätzliche Hub-Platine oder
DummyCar-Schaltung ist nicht erforderlich. DummyCar war ein früherer Entwicklungsaufbau.
Die dafür weiterhin im Code vorgesehenen Anschlüsse bleiben beim einfachen
Hub unbeschaltet; Einzelheiten stehen in `01_Firmware/BUILD.md` im ZIP.

Für den Gehäusedruck verweist die Paketdokumentation auf
[360Druck.de](https://360druck.de). Gehäuse-Druckdateien sind nicht im ZIP
enthalten; die mitgelieferten 3MF-/STEP-Dateien sind Materialleisten zum
Sortieren der Bauteile.

Die Hardwareunterlagen sind ein Entwicklungsstand und **keine neue
Fertigungsfreigabe**. Historischer Gerbersatz und später geänderte KiCad-Quellen
sind nicht als deckungsgleich freigegeben. Die NOS-/Box-Platine wird jeweils nur
für eine der beiden Varianten bestückt.

Vor Bestellung, Bestückung oder Inbetriebnahme die `README.md`,
`03_Hardware/README.md`, `03_Hardware/KiCad_Quellen/QUELLSTAND.md` und
`SICHERHEIT_UND_HAFTUNG.md` im ZIP lesen. Die dort beschriebenen Einschränkungen,
Bauteil- und Variantenhinweise gelten weiterhin.

Persönliche Hilfestellung beim Nachbau, Flashen oder Einrichten wird nicht
angeboten. Das Paket richtet sich an Personen, die den Aufbau und die nötigen
Prüfungen eigenständig durchführen können.

## Nutzung und Lizenzen

Das Gesamtpaket wird als **Source Available für nichtkommerzielle Nutzung**
bereitgestellt und ist kein Open Source im OSI-Sinn. Für die eigenen
Firmwarebeiträge gilt PolyForm Noncommercial 1.0.0; für die eigenen Hardware-
und Dokumentationsbeiträge CC BY-NC-SA 4.0.

Fremde Bestandteile behalten ihre eigenen Lizenzbedingungen. Insbesondere
werden KiCad-Bibliotheksinhalte durch die NoxCtrL-Lizenzen nicht neu lizenziert
oder zusätzlich eingeschränkt. Verbindlich sind die genaue Zuordnung in
`LICENSE.md`, die `THIRD_PARTY_NOTICES.md` und die vollständigen Texte unter
`LICENSES/` im ZIP.
