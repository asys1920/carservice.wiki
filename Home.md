# Car Service

## Funktionsbeschreibung

Dieser Service ist für die Verwaltung der Autos zuständig. Dafür bietet er folgende Funktionen für Autos:
- Erstellen
- Löschen
- TÜV und HU aktualisieren
- Reservierungen / Werkstatttermine
  - anlegen
  - abfragen
  - löschen
- Nicht mehr im Firmeninventar setzen

*Weiterführende Gedanken:*
- Werkstatttermine werden wie Reservierungen behandelt, wobei der Mitarbeiter nach eigenem Ermessen oder nach Angaben der Werkstatt ein Enddatum hinterlegen kann.
- Nicht mehr im Firmeninventar oder ein Werstatttermin gebucht wird, müssen Kollisionen mit bestehenden Reservierungen behandelt werden (in der Auftragsverwaltung).
- Car Service kümmert sich auch um die Verfügbarkeit des Autos. Auftragsverwaltung kümmert sich um die Plausibilität der Reservierungen (Businesslogik).

## Schnittstellen

Befindet sich in der Subdomäne *Stammdaten-Verwaltung* und kommuniziert mit der Subdomäne *Business-Logik*.

**#TODO: Welche Schnittstellen sollen beschrieben werden??**
- zwischen den Services
- zu Nutzergruppen (Kunde, Mitarbeiter, Admin, ...)
- REST Schnittstelle?

## #TODO: Datenmodell