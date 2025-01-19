# 1. Einleitung
Das Ziel dieses Test-Konzepts ist es, eine strukturierte Strategie für das Testen der BizTrips-App zu entwickeln. Diese App verwaltet eine Trip-Liste und eine Wunschliste, wobei Benutzer Reisen hinzufügen und nach spezifischen Kriterien filtern können.

Im Rahmen dieses Test-Konzepts wird die Qualität und Funktionsfähigkeit der App sichergestellt, um die Benutzerfreundlichkeit und Stabilität der Anwendung zu gewährleisten. Dazu werden verschiedene Testmethoden und -techniken verwendet, um sicherzustellen, dass die App alle funktionalen Anforderungen erfüllt und keine Fehler auftreten.

# 2. Teststrategie
## 2.1 Testziele
Die Hauptziele der Tests für diese App sind:

Funktionale Tests: Sicherstellen, dass die App die funktionalen Anforderungen erfüllt, wie z.B. das Hinzufügen und Entfernen von Reisen zur Wunschliste, das Filtern von Reisen und die richtige Anzeige von Daten.
Benutzerinteraktions-Tests: Überprüfen der Benutzeroberfläche und der Interaktionen mit der App, um sicherzustellen, dass sie benutzerfreundlich ist und reibungslos funktioniert.
Fehlerbehandlung: Überprüfen, ob die App auf Fehlerfälle angemessen reagiert (z.B. beim Fehlen von Daten, fehlerhaften API-Aufrufen oder ungültigen Benutzereingaben).
Usability-Tests: Sicherstellen, dass die App intuitiv und benutzerfreundlich ist.
Performance-Tests: Überprüfen, wie gut die App bei hoher Last oder großem Datenvolumen funktioniert (optional, falls relevant).

## 2.2 Testarten
Unit-Tests:
Testen einzelner Komponenten und Funktionen wie TripList, Wishlist, App und der Interaktionen zwischen diesen Komponenten.
Testen von Funktionen, wie z.B. addToWishlist, removeFromWishlist, oder der Filterlogik.
Integrationstests:
Testen, ob mehrere Komponenten zusammenarbeiten. Z.B. die Integration von TripList und Wishlist oder die Interaktion mit der API.
End-to-End-Tests:
Testen des gesamten Prozesses in der App, z.B. das Hinzufügen eines Trips zur Wunschliste und die Filterung der Trips.
UI-Tests:
Sicherstellen, dass das Layout korrekt ist und Benutzeroberflächenelemente wie Schaltflächen, Eingabefelder und Filter ordnungsgemäß funktionieren.
Akzeptanztests:
Sicherstellen, dass die App die Anforderungen des Benutzers erfüllt, insbesondere im Hinblick auf Benutzerfreundlichkeit und Funktionalität.

## 2.3 Testmethoden
Manuelle Tests: Um schnell neue Features und Änderungen zu validieren.
Automatisierte Tests: Vor allem für wiederholbare Tests, wie Unit-Tests und End-to-End-Tests.
Tools für automatisierte Tests: Jest, React Testing Library, Cypress.

## 2.4 Testumgebung
Betriebssystem: Windows/macOS/Linux (je nach den Zielplattformen).
Browser: Chrome, Firefox, Safari (für Web-Tests).
Testsuite: Jest (für Unit- und Integrationstests), Cypress (für End-to-End-Tests).
CI/CD: GitHub Actions oder CircleCI für automatisierte Builds und Tests.


# 3. Testaufbau und -durchführung
## 3.1 Testfallbeschreibung
Jeder Testfall enthält die folgenden wichtigen Elemente:

Testfall-ID: Eine eindeutige Identifikation des Tests.
Testziel: Die zu testende Funktion oder Eigenschaft.
Vorbedingungen: Etwaige Voraussetzungen oder Setup vor der Durchführung des Tests.
Testschritte: Die Schritte, die ausgeführt werden müssen, um den Test zu erreichen.
Erwartetes Ergebnis: Das erwartete Ergebnis, das nach Ausführung der Testschritte erzielt werden sollte.
Tatsächliches Ergebnis: Das Ergebnis, das während des Tests beobachtet wurde.
Status: Der Status des Tests (bestanden/fehlgeschlagen).
Bemerkungen: Zusätzliche Bemerkungen oder Hinweise.

## 3.2 Testfallbeispiel
Testfall-ID: TC001
Testziel: Überprüfen der richtigen Anzeige des App-Headers.
Vorbedingungen: Die App muss aufgerufen worden sein.
Testschritte:
Die App im Browser öffnen.
Den Text "Welcome to BizTrips App" suchen.
Erwartetes Ergebnis: Der Text "Welcome to BizTrips App" ist auf der Seite sichtbar.
Tatsächliches Ergebnis: [Zu berichten, ob der Text sichtbar war.]
Status: [Bestanden/Fehlgeschlagen]
Bemerkungen: Keine.

## 3.3 Testfälle für verschiedene Komponenten
### 3.3.1 Tests für TripList-Komponente
Testfall: Die TripList sollte beim Laden der Daten eine "Lade"-Nachricht anzeigen.
Testfall: TripList sollte die Trips korrekt anzeigen, nachdem die Daten erfolgreich geladen wurden.
Testfall: TripList sollte Trips korrekt filtern, wenn ein Monat ausgewählt wird.

### 3.3.2 Tests für Wishlist-Komponente
Testfall: Die Wishlist sollte anfangs eine leere Liste anzeigen.
Testfall: Trips sollten der Wishlist hinzugefügt werden können.
Testfall: Die Wishlist sollte es dem Benutzer ermöglichen, Trips zu entfernen.

### 3.3.3 Tests für App-Komponente
Testfall: Die App sollte mit der richtigen Überschrift geladen werden.
Testfall: Die App sollte den Status der Wishlist korrekt anzeigen.

## 3.4 Daten und APIs für Tests
Mock-Daten: Da die App mit einer externen API arbeitet, werden für die Tests Mock-Daten verwendet.
Mocking der API: Die fetch-Anfragen werden in den Tests gemockt, um sicherzustellen, dass die Tests stabil und unabhängig von einer realen API sind.


# 4. Testmanagement
## 4.1 Testabdeckung
Codeabdeckung: Der Test soll mindestens 80-90% der wichtigen Funktionen der Anwendung abdecken, wobei insbesondere die zentralen Funktionen (z.B. Hinzufügen von Reisen zur Wunschliste, Filterfunktionen) getestet werden.
Funktionale Abdeckung: Alle kritischen Benutzerfunktionen sollten getestet werden, einschließlich der Reisefilterung, des Hinzufügens und Entfernens von Trips zur Wunschliste und der Anzeige von Fehlernachrichten.

## 4.2 Testdurchführung
Die Tests sollten in der folgenden Reihenfolge durchgeführt werden:

Unit-Tests: Werden zuerst durchgeführt, um sicherzustellen, dass jede Funktion ordnungsgemäß funktioniert.
Integrationstests: Überprüfen, ob die einzelnen Komponenten korrekt zusammenarbeiten.
End-to-End-Tests: Testen den gesamten Workflow, z.B. das Hinzufügen eines Trips zur Wunschliste und das Filtern von Trips.
UI-Tests: Überprüfen das Benutzerinterface auf Fehler oder Probleme mit der Darstellung und Interaktivität.
Abnahmetests: Sicherstellen, dass die App alle Anforderungen erfüllt und benutzerfreundlich ist.

## 4.3 Testberichte und -dokumentation
Nach jedem Testdurchlauf wird ein Testbericht erstellt, der die Ergebnisse und etwaige Fehler dokumentiert. Der Testbericht enthält:

Eine Zusammenfassung der durchgeführten Tests.
Details zu den erfolgreich bestandenen Tests.
Eine Liste der fehlgeschlagenen Tests und deren Ursachen.
Verbesserungsvorschläge zur Behebung der Fehler.

# 5. Abschluss und Fazit
Dieses Test-Konzept sorgt dafür, dass alle funktionalen und nicht-funktionalen Anforderungen der BizTrips-App überprüft werden, um eine hohe Qualität und Benutzerfreundlichkeit sicherzustellen. Durch die Kombination von manuellen und automatisierten Tests sowie durch kontinuierliches Testen während der Entwicklung wird sichergestellt, dass die App fehlerfrei und zuverlässig ist.







