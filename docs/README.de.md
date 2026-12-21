# smart1 EMS für Home Assistant

[![CI](https://github.com/philipp-reede/ha-smart1/actions/workflows/ci.yml/badge.svg)](https://github.com/philipp-reede/ha-smart1/actions/workflows/ci.yml)
[![HACS validation](https://github.com/philipp-reede/ha-smart1/actions/workflows/validate.yml/badge.svg)](https://github.com/philipp-reede/ha-smart1/actions/workflows/validate.yml)
[![Neueste Version](https://img.shields.io/github/v/release/philipp-reede/ha-smart1?display_name=tag&sort=semver&label=Version)](https://github.com/philipp-reede/ha-smart1/releases/latest)
[![Lizenz](https://img.shields.io/badge/Lizenz-MIT-blue.svg)](https://github.com/philipp-reede/ha-smart1/blob/main/LICENSE)

<p align="center">
  <img src="https://raw.githubusercontent.com/philipp-reede/ha-smart1/main/custom_components/smart1_ems/brand/icon.png" width="128" alt="Logo der smart1 EMS Integration">
</p>

Eine inoffizielle, ausschließlich lesende Home-Assistant-Integration für das
smart1 Energiemanagementsystem. Sie ruft Messwerte über die CSV-API des smart1
Portals ab und bildet neben der Photovoltaikanlage auch Netzanschluss, Batterie,
Wallbox, Wärmepumpe und Zusatzheizung ab.

> **Inoffizielles Community-Projekt:** Diese Integration ist kein offizielles
> smart1 Release und weder mit smart1 verbunden noch von smart1 freigegeben. Die
> Implementierung basiert auf der
> [offiziellen Dokumentation der smart1 CSV-Portal-API](https://data.smart1.eu/s/W3M4E8EkqMAPWqL?dir=/01%20SOFTWARE%20%26%20FIRMWARE/02%20PORTAL&editing=false&openfile=true).

> **Entwicklungshinweis:** Die gesamte Integration wurde in einem
> KI-gestützten Vibe-Coding-Prozess mit OpenAI Codex erstellt. Änderungen werden
> durch automatisierte Tests und an einer realen smart1 Anlage geprüft.

> Das Projekt ist eine frühe öffentliche Beta-Version. Es wurde wiederholt mit
> einer realen smart1 Anlage sowie Home Assistant Core 2026.7.4, 2026.8.3,
> 2026.9.3, 2026.10.2 und 2026.11 geprüft. Home Assistant OS 18.3 wurde mit
> Core 2026.9.3 bestätigt.

[English documentation](../README.md) ·
[Installation](#installation-über-marketplace-oder-hacs) ·
[Screenshots](#screenshots) ·
[Energy Dashboard](#energy-dashboard) ·
[Fehler melden](#fehler-melden) ·
[Roadmap](#roadmap)

## Auf einen Blick

| | |
| --- | --- |
| Zugriff | Ausschließlich lesendes Cloud-Polling über die offizielle CSV-Portal-API |
| Einrichtung | Home-Assistant-Oberfläche mit verdecktem persönlichem API-Schlüssel |
| Geräte | EMS, PV, Wechselrichter, Netz, Batterie, Wallbox, Wärmepumpe und Zusatzheizung |
| Energy Dashboard | PV, Netz, Batterie und ausgewählte Einzelverbraucher |
| Energiehistorie | Automatischer Import von bis zu 365 Tagen Energie- und stündlicher Leistungshistorie für das Energy Dashboard |
| Getestete Hardware | M-TEC Energy Hero, Energy Butler, Energy Heater, AP440 Wärmepumpe und KEBA Wallbox |

## Funktionen

- Automatische Erkennung von Anlage und Messpunkten
- Auswahl der Energy-Dashboard-Rollen bei der Ersteinrichtung mit erkannten
  Empfehlungen; die Auswahl bleibt später über **Konfigurieren** änderbar
- Live-Sensoren für Leistung, Energie, Temperaturen, Prozentwerte und Diagnosen
- Optionale physische Wechselrichter-Geräte aus dem dokumentierten
  Wechselrichter-Endpunkt mit AC-/DC-Leistung und DC-Spannung je PV-String sowie
  Wechselrichtertemperatur als Diagnosesensoren
- Stabile Gerätekennungen für physische Wechselrichter, wenn das Portal nur die
  Groß-/Kleinschreibung oder numerische Nullauffüllung einer Wechselrichter-ID
  ändert. Gleichwertige ältere Registry-Geräte werden zusammengeführt;
  Entitätszuordnungen, Bereiche und Benutzeranpassungen bleiben erhalten
- Optionale Modulfeld-Diagnosen für installierte Leistung, Ausrichtung, Neigung
  und konfigurierte Verschattungszeiträume
- Optionale statische Diagnosen für aktive Wechselrichter-Bussysteme und ihre
  dokumentierten Herstellerprotokolle
- Automatische Wiederholung und Wiederherstellung, wenn optionale
  Wechselrichter-, Modulfeld- oder Bus-Topologie beim Start vorübergehend nicht
  verfügbar ist
- Ladezustand der Batterie aus dem strukturierten smart1 `SOC`-Signal
- Exakte PV-Produktion aus dem dokumentierten kumulativen PV-Endpunkt
- Energy-Dashboard-Statistiken für Netz, Batterie, Wallbox, Wärmepumpe und
  Zusatzheizung
- Automatischer Import von bis zu 365 Tagen Energy-Dashboard-Energiehistorie
  im Hintergrund mit persistenter Nachholung nach längeren Home-Assistant-
  oder Portal-Ausfällen
- Sichere externe stündliche Leistungshistorie für PV-Erzeugung, signierte
  Netzleistung und signierte Batterieleistung, ohne Recorder-eigene
  Statistiken der Live-Entitäten zu überschreiben
- Persistente, begrenzte tägliche Einzel-Tages-Prüfungen für Zeitzonen- und
  lokale Tagesgrenzen, die noch nicht sicher rekonstruiert werden können. Die
  betroffene Energierolle bleibt unverändert, während unabhängige Rollen weiter
  aktualisiert werden
- Redigierte Home-Assistant-Diagnosen ohne API-Schlüssel, Anlagen-IDs,
  Messpunkt-IDs oder Messwerte

Alle Zugriffe auf das Portal sind lesend. Die Integration stellt keine Schalter,
Befehle oder andere Steuerungsmöglichkeiten bereit.

## Screenshots

**Einrichtung mit verdecktem API-Schlüssel**

<p align="center">
  <img src="https://raw.githubusercontent.com/philipp-reede/ha-smart1/main/docs/images/setup-api-key.jpg" width="720" alt="Einrichtung von smart1 EMS mit verdecktem API-Schlüssel">
</p>

<details>
  <summary><strong>Vorgeschlagene Leistungsmesspunkte für abgeleitete Energierollen bei der Einrichtung</strong></summary>
  <p align="center">
    <img src="https://raw.githubusercontent.com/philipp-reede/ha-smart1/main/docs/images/setup-energy-roles.png" width="500" alt="Ersteinrichtung von smart1 EMS mit vorgeschlagenen Messpunkten für Netzbezug und -einspeisung, Batterieladung und -entladung, Wallbox, Wärmepumpe und Zusatzheizung">
  </p>
</details>

**Automatisch erkannte Geräte**

<p align="center">
  <img src="https://raw.githubusercontent.com/philipp-reede/ha-smart1/main/docs/images/device-overview.jpg" width="900" alt="Home-Assistant-Geräteübersicht für smart1 EMS">
</p>

<details>
  <summary><strong>Batteriekonfiguration mit Live-Leistung für das Energy Dashboard</strong></summary>
  <p align="center">
    <img src="https://raw.githubusercontent.com/philipp-reede/ha-smart1/main/docs/images/energy-battery.jpg" width="500" alt="Konfiguration von Batterieladung, Entladung, Live-Leistung und Ladezustand">
  </p>
</details>

## Kompatibilität

Die Integration verwendet die gemeinsame, offiziell dokumentierte CSV-API der
smart1 Portale. Sie sollte deshalb mit allen smart1 Portalen funktionieren, die
die dokumentierten Endpunkte und kompatible Messpunkt-Metadaten bereitstellen.
Praktisch getestet werden konnte sie bisher nur mit einer Anlage:

| Komponente | Getestete Hardware | Getestete Versionen | Validierung | Nachweis |
| --- | --- | --- | --- | --- |
| EMS und Portal | M-TEC Energy Hero PV V2 EMS | Hardware `RevA.2024`, Software `1.28.57` und `1.28.59` | Praxistest erfolgreich | [#13](https://github.com/philipp-reede/ha-smart1/issues/13) |
| Wechselrichter und Speicher | M-TEC Energy Butler 20 kW 3G40 | Firmware `V04.02.00.02-V23.54.05.00` | Praxistest erfolgreich | [#13](https://github.com/philipp-reede/ha-smart1/issues/13) |
| Zusatzheizung | M-TEC Energy Heater 9 kW 3P 1G | Hardware `V12.12`, Firmware `V47.22.18.24` | Praxistest erfolgreich | [#13](https://github.com/philipp-reede/ha-smart1/issues/13) |
| Wallbox | KEBA P40 M-TEC | Software `1.4.5` bis Release `1.5.2`; alle Zwischenstände ohne beobachtete Funktionseinschränkungen getestet | Praxistest erfolgreich | [#13 für 1.4.5](https://github.com/philipp-reede/ha-smart1/issues/13); Versionen bis 1.5.2 am 05.11.2026 gemeldet |
| Wärmepumpe | M-TEC AP440 | Nicht angegeben | Praxistest erfolgreich | [#13](https://github.com/philipp-reede/ha-smart1/issues/13) |
| Home-Assistant-System | Home Assistant OS | Core `2026.7.4`, `2026.8.3`, `2026.9.3`, `2026.10.2` und `2026.11`; OS `18.3` und Supervisor `2026.09.2` mit Core `2026.9.3` getestet | Praxistest erfolgreich | [#13 bis Core 2026.9.3](https://github.com/philipp-reede/ha-smart1/issues/13); Einrichtungsprüfung mit Core 2026.10.2 vom 19.10.2026; Migration und Marketplace-Installation mit Core 2026.11 am 05.11.2026 erfolgreich geprüft |

Diese Angaben dokumentieren bestätigte Testkombinationen und keine
Mindestversionen. Bericht
[#13](https://github.com/philipp-reede/ha-smart1/issues/13) wurde mit smart1 EMS
`v0.6.1`, Home Assistant Core `2026.7.4` und `portal.smart1.eu` erstellt. Die
gleiche Anlage wurde anschließend mit Energy Hero Software `1.28.59` und Home
Assistant Core `2026.8.3` erneut erfolgreich getestet. Beim jüngsten
Referenztest wurde smart1 EMS unter Home Assistant OS `18.3`, Supervisor
`2026.09.2` und Home Assistant Core `2026.9.3` direkt von `v0.6.6` auf `v0.7.0`
aktualisiert. Die Integration startete stabil und ohne Warnungen oder
beobachtete Auffälligkeiten. Die bisherigen Geräte- und Entitätszuordnungen
blieben unverändert plausibel, alle sieben Rollen des Energy Dashboards waren
belegt und sowohl der PV- als auch der abgeleitete Energie-Historienimport
wurden vollständig abgeschlossen. Im
Energy Dashboard traten keine Auffälligkeiten auf.
Die bereinigte Diagnose meldete 77 Messpunkte, einen Wechselrichter mit zwei
aktiven Strings und zwei
vollständig beschriebenen Modulfeldern. Der PV-Plausibilitätstest erfasste alle
288 Fünf-Minuten-Werte des Vortags ohne Lücke; die Abweichung zum exakten
Tageswert betrug nur 0,78 %. Die Reauthentifizierung wurde bei diesem normalen
Aktualisierungstest nicht ausgelöst. Der vollständige Testverlauf ist im
[Kompatibilitätsbericht #13](https://github.com/philipp-reede/ha-smart1/issues/13#issuecomment-5828037865)
dokumentiert.

In einer separaten Folgeprüfung wurde die Ersteinrichtung einschließlich der
Bestätigung aller sieben vorgeschlagenen abgeleiteten Energierollen mit Home
Assistant Core `2026.10.2` erfolgreich abgeschlossen.

Auch zwei Folgeprüfungen mit Home Assistant Core `2026.11` waren erfolgreich.
Auf dem Produktivsystem funktionierte smart1 EMS `v0.9.3` nach dem Core-Upgrade
weiter und ließ sich anschließend erfolgreich auf `v0.9.4` aktualisieren. Auf
einem separaten Testsystem wurde das bisherige Verzeichnis
`custom_components/smart1_ems` entfernt und `v0.9.4` danach erfolgreich über
den integrierten Marketplace installiert.

Auch die KEBA P40 M-TEC Wallbox wurde von Software `1.4.5` bis Release `1.5.2`
aktualisiert. Sämtliche Zwischenstände liefen ohne beobachtete
Funktionseinschränkungen.

Aktive Wechselrichter-Buskonfigurationen, Anlagen mit mehreren Wechselrichtern
und andere smart1 Portale oder Hardwarekombinationen konnten noch nicht an
einer realen Anlage bestätigt werden.

Andere Anlagen und Hardwarekombinationen können abweichende Messpunktnamen oder
Schnittstellen-Metadaten verwenden. Diagnosen solcher Systeme helfen dabei, die
Erkennungsregeln zu erweitern. Erfolgreiche oder teilweise erfolgreiche Tests
können über den
[Kompatibilitätsbericht](https://github.com/philipp-reede/ha-smart1/issues/new?template=compatibility_report.yml)
gemeldet werden.

## Installation über Marketplace oder HACS

smart1 EMS ist im Community-Katalog verfügbar, den Home Assistant ab Core
2026.11 im integrierten Marketplace und auf älteren Core-Versionen über HACS
bereitstellt:

[![Home Assistant öffnen und dieses Repository im Marketplace oder in HACS anzeigen](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=philipp-reede&repository=ha-smart1&category=integration)

### Home Assistant Core 2026.11 und neuer

1. **Einstellungen → Marketplace** öffnen und den Hinweis zu
   Community-Inhalten bestätigen, falls Home Assistant ihn anzeigt.
2. Nach **smart1 EMS** suchen, die Repository-Seite öffnen und
   **Installieren** auswählen.
3. Die angezeigte Version prüfen und erneut **Installieren** auswählen.
4. Mit der anschließend geöffneten Integrationseinrichtung fortfahren.

Durch den Konfigurationsdialog kann eine neue Marketplace-Installation ohne
Neustart geladen werden. Nach dem Aktualisieren oder Entfernen einer bereits
geladenen Integration zeigt Home Assistant bei Bedarf eine Reparatur zum
Neustart an.

### Home Assistant Core 2026.10 und älter

1. HACS in Home Assistant öffnen.
2. Unter den Integrationen nach **smart1 EMS** suchen.
3. **Herunterladen** auswählen.
4. Home Assistant neu starten.

Das frühere Hinzufügen als benutzerdefiniertes Repository ist nicht mehr
erforderlich. Beim Upgrade eines Systems mit HACS auf Home Assistant 2026.11
übernimmt der Marketplace installierte Repositories, benutzerdefinierte
Repositories und Update-Entitäten automatisch. Bestehende Installationen
erhalten weiterhin Aktualisierungen und müssen nicht neu installiert werden.
Der Button oben verwendet absichtlich weiterhin den versionsübergreifenden
`hacs_repository`-Link: Vor Core 2026.11 öffnet er HACS, ab Core 2026.11 den
Marketplace.

## Einrichtung

Für die Nutzung der smart1 CSV-Portal-API ist weder eine Zusatzlizenz noch ein
Portal-Premium-Abo nötig. Du benötigst weiterhin einen persönlichen
API-Schlüssel mit Zugriff auf deine Anlage.

1. **Einstellungen → Geräte & Dienste** öffnen.
2. **Integration hinzufügen** wählen und nach **smart1 EMS** suchen.
3. Den persönlichen API-Schlüssel aus dem smart1 Portal eingeben. Das Feld ist
   verdeckt; der Schlüssel wird im Home-Assistant-Konfigurationseintrag
   gespeichert.
4. Falls mehrere Anlagen verfügbar sind, die gewünschte Anlage auswählen.
5. Unter **Abgeleitete Energie konfigurieren** die vorgeschlagenen
   Leistungsmesspunkte für die erkannten Energy-Dashboard-Rollen prüfen. Eine
   Rolle auf **—** belassen, wenn sie deaktiviert bleiben soll. Aus den
   gewählten Messpunkten wird die Energie anhand der 5-Minuten-Leistungshistorie
   berechnet. Die Seite mit **OK** bestätigen, um die Einrichtung abzuschließen;
   die Auswahl bleibt später über **Konfigurieren** änderbar.

Jede Anlage kann nur einmal eingerichtet werden. Lehnt das Portal den
gespeicherten Schlüssel später ab, öffnet Home Assistant einen Reparaturdialog.
Der Ersatzschlüssel wird nur übernommen, wenn er weiterhin Zugriff auf dieselbe
Anlage gewährt; Geräte, Entitäten und Energy-Dashboard-Statistiken behalten ihre
bisherigen Kennungen.

Die Live-Entitäten stehen anschließend zur Verfügung. Der Import der
Energiehistorie startet automatisch im Hintergrund und wird auch nach späteren
Neustarts ausgeführt. Der erste Import kann abhängig von der Antwortzeit des
Portals mehrere Minuten dauern.

## Energy Dashboard

Bei der Ersteinrichtung schlägt die Integration erkannte Leistungsmesspunkte für
die verfügbaren Energierollen vor und wählt die Empfehlungen voraus. Die Auswahl
bleibt bewusst explizit, weil eine smart1 Anlage mehrere Messpfade für dasselbe
physische Gerät bereitstellen kann. Später lässt sie sich unter **Einstellungen →
Geräte & Dienste → smart1 EMS → Konfigurieren** prüfen oder ändern.

Danach können unter **Einstellungen → Dashboards → Energie** folgende
Statistiken hinzugefügt werden:

| Bereich | smart1 EMS Statistik |
| --- | --- |
| PV-Erzeugung | smart1 EMS PV production |
| Netzbezug | smart1 EMS grid import |
| Netzeinspeisung | smart1 EMS grid export |
| Batterieladung | smart1 EMS battery charge |
| Batterieentladung | smart1 EMS battery discharge |
| Einzelgeräte | Wallbox, Wärmepumpe und Zusatzheizung |

Die PV-Gesamtsumme stammt aus dem dokumentierten kumulativen Endpunkt und wird
anhand des gemessenen 5-Minuten-Leistungsprofils auf Stunden verteilt. Dadurch
bleibt die exakte Tagessumme erhalten und die stündliche Energieverteilung ist
zeitlich konsistent.

Die übrigen Energiewerte sind Schätzungen aus 5-Minuten-Leistungswerten. Lücken
von mehr als 15 Minuten werden nicht überbrückt. Unvollständige Portaldaten
können deshalb zu niedrigeren Summen führen.

Zusätzlich importiert die Integration bis zu 365 Tage stündliche externe
Leistungsstatistiken für PV-Erzeugung, signierte Netzleistung (Bezug minus
Einspeisung) und signierte Batterieleistung (Entladung minus Ladung). Sie
befüllt oder überschreibt dabei niemals Recorder-eigene Statistiken der
Live-Leistungsentitäten.

Laut smart1-Kundeninformation und anschließender Klarstellung beträgt die
Aufbewahrungsfrist für 5-Minuten-Detaildaten ab dem 1. Januar 2027 sowohl ohne
Premium-Abo als auch mit Portal Premium Basic zwölf Monate. Historische
PV-Tageswerte sollen laut smart1 auch nach Ablauf der Premium-Basic-Lizenz
abrufbar bleiben; dies wurde noch nicht praktisch bestätigt. Die
Integration fragt bis zu 365 Tage Historie ab, soweit das Portal die Daten
noch über die API bereitstellt. Monats- und Jahreswerte liefern nicht die
für Stundenstatistiken nötigen Details. Bereits in Home Assistant importierte
Statistiken bleiben von der Aufbewahrungsfrist des Portals unberührt.

Die gewünschte Statistik wird in den Einstellungen des Energy Dashboards unter
**Leistung / Stromquellen** manuell ausgewählt. Die Integration ändert diese
Auswahl nicht automatisch. Home Assistant unterstützt je Quelle nur eine
`stat_rate`-Auswahl und kann deshalb die beiden verfügbaren Ansichten nicht
kombinieren:

| Auswahl für die Stromquelle | Ergebnis |
| --- | --- |
| Externe Leistungsstatistik von smart1 EMS | Bis zu 365 Tage Portalhistorie, aber kein echter Live-Zustand; die aktuelle **Jetzt**-/Sankey-Anzeige steht deshalb auf `0` |
| Vorhandene Live-Leistungsentität von smart1 EMS | Aktuelle **Jetzt**-/Sankey-Anzeige, aber Historie erst ab dem Zeitpunkt, an dem Recorder Statistiken für diese Entität erfasst |

Die auswählbaren externen Statistiken heißen `smart1 EMS PV power
(<Zeitzone>)`, `smart1 EMS grid power (<Zeitzone>)` und `smart1 EMS battery
power (<Zeitzone>)`, sofern der jeweils vollständige Quellsatz verfügbar ist.

Für die historische Ansicht werden ausschließlich die Leistungsfelder
geändert. Energiezähler, Kosten, Vergütungen, Prognosen und der Ladezustand der
Batterie bleiben unverändert:

| Quelle im Energy Dashboard | Diese Energieauswahl beibehalten | Auswahl für die historische Leistung |
| --- | --- | --- |
| PV-Module | `smart1 EMS PV production` | Unter **Leistung der PV-Erzeugung** `smart1 EMS PV power (<Zeitzone>)` auswählen |
| Netzanschluss | `smart1 EMS grid import` und `smart1 EMS grid export` | **Standard** auswählen und unter **Leistungsmessung** `smart1 EMS grid power (<Zeitzone>)` einstellen |
| Batteriesystem | `smart1 EMS battery charge`, `smart1 EMS battery discharge` und den bisherigen Ladezustandssensor | **Standard** auswählen und unter **Leistungsmessung** `smart1 EMS battery power (<Zeitzone>)` einstellen |

Für die externen Netz- und Batteriestatistiken muss **Standard** ausgewählt
werden. **Invertiert** und **Zwei Sensoren** dürfen nicht mit einer externen
Statistik kombiniert werden: Home Assistant erzeugt in diesen Modi einen
Hilfssensor aus Live-Entitätszuständen. Eine externe Statistik besitzt keinen
solchen Zustand. Der Hilfssensor bliebe deshalb bei null und die importierte
Batteriehistorie würde unter **Stromquellen** fehlen.

Der erste Import läuft im Hintergrund und kann mehrere Minuten dauern. Nach dem
Speichern der Energy-Dashboard-Einstellungen sollte das Dashboard neu geladen
werden. Unterbrochene Jahresimporte und längere Home-Assistant-Ausfallzeiten
werden ab dem letzten bestätigten Tag fortgesetzt; vorübergehend unvollständige
historische Tage werden begrenzt erneut geprüft. Fehlende Portalwerte werden
nicht als null interpretiert: Eine bereits gespeicherte Stunde bleibt erhalten,
bis ein vollständiger Ersatz berechnet werden kann.

Die Statistik-ID berücksichtigt sowohl die ausgewählten Portalquellen als auch
die Home-Assistant-Zeitzone, mit der Portalzeitstempel interpretiert werden.
Nach einer Änderung muss die Integration neu geladen und die neu erzeugte
externe Statistik im Energy Dashboard ausgewählt werden. Die alte Statistik
bleibt absichtlich erhalten, statt sie destruktiv neu zuzuordnen oder zu
löschen.

## Fehler melden

Reproduzierbare Probleme bitte über das strukturierte
[Fehlerformular](https://github.com/philipp-reede/ha-smart1/issues/new?template=bug_report.yml)
melden. Erfolgreiche Tests mit anderen Portalen oder Hardwarekombinationen
können über den
[Kompatibilitätsbericht](https://github.com/philipp-reede/ha-smart1/issues/new?template=compatibility_report.yml)
geteilt werden. Niemals API-Schlüssel oder andere Zugangsdaten veröffentlichen.
Protokolle und Diagnosen sollten vor dem Anhängen geprüft werden, auch wenn die
Integrationsdiagnose Zugangsdaten, Kennungen und Messwerte gezielt entfernt.

## Bekannte Einschränkungen

- In der getesteten Anlage konnte der M-TEC Energy Hero mit Softwareversion
  `1.28.59` nur eine Wallbox gleichzeitig verwalten.
- Die Verfügbarkeit der Daten hängt vom smart1 CSV-Portal ab.
- Wechselrichterdiagnosen benötigen die optionalen Endpunkte für
  Wechselrichter-Metadaten und detaillierte Photovoltaikdaten. Stellt ein Portal
  diese nicht bereit, funktionieren alle übrigen Geräte und Sensoren weiter.
- Die Modulfeld-Konfiguration benötigt den optionalen dokumentierten
  Modulfeld-Endpunkt und wird ausgelassen, wenn das Portal ihn nicht bereitstellt.
- Die Wechselrichter-Buskonfiguration benötigt den optionalen dokumentierten
  Bus-Endpunkt. Leere Busplätze und Portale ohne diesen Endpunkt erzeugen keine
  Entitäten.
- Historische Energiewerte außerhalb der PV-Anlage werden aus
  5-Minuten-Leistungswerten berechnet, weil die getestete Anlage keine
  verwendbaren linearen Summenzähler über den kumulativen Endpunkt liefert.
- Home Assistant erlaubt je Quelle im Energy Dashboard nur eine
  `stat_rate`-Auswahl. Die externe Leistungsstatistik bietet bis zu 365 Tage
  Historie, aber keinen Live-Zustand; die aktuelle **Jetzt**-/Sankey-Anzeige
  steht deshalb auf `0`. Die vorhandene Live-Leistungsentität zeigt den
  aktuellen Fluss, ihre Historie beginnt aber erst mit der Erfassung durch
  Recorder. Die Auswahl bleibt manuell und die Integration ändert die
  Energy-Dashboard-Einstellung nicht automatisch.
- Eine geänderte Home-Assistant-Zeitzone oder eine andere ausgewählte
  Portalquelle erzeugt eine neue externe Leistungsstatistik-ID. Danach die
  Integration neu laden und die neue Statistik auswählen; die alte Zeitreihe
  bleibt absichtlich erhalten.
- Eine persistente Abdeckung je Statistik setzt fehlgeschlagene oder
  unterbrochene Historienabrufe fort und repariert bei älteren Installationen
  einmalig das unterstützte Zeitfenster. Ein erfolgreicher Abruf ohne Daten
  bleibt unbekannt statt null. Innerhalb des unterstützten 365-Tage-Fensters
  wird der Tag in einer begrenzten Round-Robin-Prüfung einzeln erneut
  abgefragt; verspätete Portaldaten können so ohne erneuten Jahresimport
  nachgeholt werden. Außerhalb dieses Fensters ist keine Wiederherstellung
  möglich.
- Verliert Recorder nur einen Teil einer bereits importierten externen
  Leistungsreihe, kann die Integration diesen Datenbankverlust nicht immer von
  absichtlich lückenhaften Portaldaten unterscheiden. Ein vollständiger Verlust
  wird automatisch neu aufgebaut; einzelne fehlende Recorder-Stunden können
  eine manuelle Recorder-Reparatur oder ein erneutes Anlegen der Integration
  erfordern, damit das unterstützte Zeitfenster unter einer neuen Statistik-ID
  erneut angefordert wird.
- Bei einer Zeitzonenmigration kann ein gespeicherter positiver Stundenwert an
  einer lokalen Tagesgrenze unteilbar sein, ein interner Quelltag ohne Daten
  bleiben oder das für eine ganzstündige Grenze benötigte Paar benachbarter
  Quelltage fehlen. Die betroffene Rolle bleibt dann unverändert: Pro Statistik
  wird höchstens ein betroffener Tag täglich erneut geprüft, während andere
  sichere Rollen weiterlaufen und kein destruktiver Ersatz erfolgt.
- Ungewöhnliche Messpunktnamen oder Schnittstellen-Metadaten können zusätzliche
  Zuordnungsregeln erfordern.
- Die Integration ist ausschließlich lesend und kann weder das EMS noch
  angeschlossene Geräte steuern.

## Roadmap

- Erkennung und Gerätezuordnung mit weiteren smart1 Portalen und
  Hardwarekombinationen validieren
- Die neuen Wechselrichter- und PV-String-Diagnosen mit weiteren
  Wechselrichtermodellen und Anlagen mit mehreren Wechselrichtern prüfen
- Modulfeld-Zuordnungen und Ausrichtungsdaten mit weiteren Dachaufteilungen
  prüfen
- Wechselrichter-Buskonfiguration und Herstellerprotokolle mit weiteren EMS-
  und Wechselrichterkombinationen prüfen
- Den Zeitraum des historischen Imports bei Bedarf konfigurierbar machen

## Projekt unterstützen

Wenn dir die Integration hilft, kannst du ihre Weiterentwicklung hier
unterstützen:

[![Buy me a beer](https://raw.githubusercontent.com/philipp-reede/ha-smart1/main/docs/images/buy-me-a-beer.svg)](https://www.buymeacoffee.com/philipp_reede)

Weitere technische Details stehen in den englischen
[`API_NOTES.md`](../API_NOTES.md).

## Lizenz

Dieses Projekt steht unter der [MIT-Lizenz](../LICENSE).
