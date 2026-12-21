# AttributeCleaner-Releases

Oeffentliches Download-Repository fuer den **B2B Attribute Cleaner**. Hier werden Kundenpakete und Anleitungen bereitgestellt, nicht die Quellcode-Historie des Entwicklungsprojekts.

## Aktuelle Version

**4.0.11-beta.1** vom 21.12.2026 ist eine Vorabversion.

- [Release und Aenderungshinweise](https://github.com/OlSayris/AttributeCleaner-Releases/releases/tag/v4.0.11-beta.1)
- [Programmpaket fuer Windows herunterladen](https://github.com/OlSayris/AttributeCleaner-Releases/releases/download/v4.0.11-beta.1/AttributeCleaner_v4.0.11-beta.1.zip)
- [Benutzerdokumentation als PDF](https://github.com/OlSayris/AttributeCleaner-Releases/releases/download/v4.0.11-beta.1/B2BAttributeCleanerV4_Benutzerdokumentation.pdf)
- [SHA-256-Pruefsumme des ZIPs](https://github.com/OlSayris/AttributeCleaner-Releases/releases/download/v4.0.11-beta.1/AttributeCleaner_v4.0.11-beta.1.zip.sha256)

Die Downloads sind ohne Repository-Einladung erreichbar. Unter `Code > Download ZIP` liegt nur dieses Download-Repository, nicht das installierbare Programmpaket; bitte den oben verlinkten Release-Download verwenden.

## Start

1. Programmpaket vollstaendig in einen eigenen lokalen Ordner entpacken.
2. Dokumentation und Aenderungshinweise lesen.
3. `START_B2BAttributeCleaner_V4.0.bat` starten und die eigenen Datenbankparameter eingeben.

Das Paket enthaelt Programm-JAR, Starter, Java-Runtime, SQL-Hinweise und Dokumentation. Es enthaelt keine gespeicherten lokalen Login-Einstellungen oder alten Laufzeitlogs. Vorhandene eigene `logs/actions` bei einem Versionswechsel getrennt sichern und bei Bedarf uebernehmen; nicht oeffentlich hochladen.

Die ZIP-Pruefsumme kann unter PowerShell mit folgendem Befehl ermittelt und mit der `.sha256`-Datei verglichen werden:

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\AttributeCleaner_v4.0.11-beta.1.zip'
```

## Wichtige Hinweise

- Die manuelle Attribut-View-Reparatur dieser Beta ist ausschliesslich fuer PostgreSQL implementiert und getestet.
- Die Reparatur richtet die View auf aktive Attributtabelle und Archiv. OLD wird nicht zusaetzlich eingebunden; noch nicht zurueckmigrierte alte Attribute sind dadurch nicht sichtbar.
- Datenbankvorbereitung, Reparatur und Loeschaktionen nur mit passender Freigabe und geprueftem Sicherungs-/Wiederherstellungskonzept ausfuehren.
- Geprueft auf PostgreSQL 16 sowie in einem lokalen MCS-Teststack mit PostgreSQL 15.18 und Java 8. Kein produktiver Kundendatenbanktest und keine neue Gesamtfreigabe aller Datenbanktypen.
- Das lokale Aktionsjournal ist nicht manipulationssicher und rekonstruiert keine frueheren oder externen Datenbankaktionen.

Bitte keine Passwoerter, kundenspezifischen Verbindungsdaten oder ungeprueften Logdateien in oeffentlichen Issues veroeffentlichen.
