# Frontend-Tests: Erklärung

## 1. App-Komponente rendert mit der richtigen Überschrift
Ziel: Überprüfen, ob die App-Komponente korrekt rendert und die richtige Überschrift anzeigt.  
Eingabe: Der Test rendert die App und prüft, ob die Überschrift "Welcome to biztrips-app" angezeigt wird.  
Erwartetes Ergebnis: Die Überschrift "Welcome to biztrips-app" wird korrekt im DOM angezeigt.  

## 2. TripList-Komponente zeigt "Loading"-Nachricht an
Ziel: Überprüfen, ob während des Ladens der Trips die "Loading"-Nachricht korrekt angezeigt wird.  
Eingabe: Der Test rendert die TripList-Komponente, während die Trips-Daten geladen werden.  
Erwartetes Ergebnis: Eine Nachricht mit dem Text "loading trips" wird angezeigt, bis die Daten erfolgreich geladen wurden.  

## 3. TripList-Komponente zeigt Trips an, wenn Daten bereitgestellt werden
Ziel: Überprüfen, ob die TripList-Komponente korrekt funktioniert und Trips anzeigt, sobald Daten erfolgreich geladen wurden.  
Eingabe: Der Test simuliert das Laden von Trips-Daten.  
Erwartetes Ergebnis: Die Trips werden korrekt angezeigt, wenn die Daten vom Backend zurückgegeben werden. Der Titel eines Trips sollte im DOM erscheinen.  

## 4. TripList-Komponente filtert Trips nach Monat
Ziel: Überprüfen, ob die Filterfunktion in der TripList-Komponente korrekt funktioniert.  
Eingabe: Der Benutzer wählt einen Monat aus der Filterdropdown-Liste.  
Erwartetes Ergebnis: Die angezeigten Trips werden korrekt nach dem ausgewählten Monat gefiltert. Nur die Trips, die im gewählten Monat stattfinden, sollten angezeigt werden.  

## 5. Wishlist-Komponente zeigt "Wishlist is empty"-Nachricht an
Ziel: Überprüfen, ob die Wishlist-Komponente die Nachricht "Wishlist is empty" korrekt anzeigt, wenn die Wishlist leer ist.  
Eingabe: Der Test rendert die Wishlist-Komponente mit einer leeren Wishlist.  
Erwartetes Ergebnis: Eine Nachricht mit dem Text "Wishlist is empty" wird angezeigt.  

## 6. Wishlist-Komponente zeigt Elemente an, wenn Daten bereitgestellt werden
Ziel: Überprüfen, ob die Wishlist-Komponente korrekt funktioniert, wenn Daten zur Wishlist hinzugefügt wurden.  
Eingabe: Der Test simuliert das Hinzufügen eines Trips zur Wishlist.  
Erwartetes Ergebnis: Die Trips erscheinen in der Wishlist, wenn sie korrekt hinzugefügt wurden. Der Titel des Trips sollte im DOM erscheinen.  

## 7. Wishlist-Komponente löscht die Wishlist, wenn der "Clear"-Button geklickt wird
Ziel: Überprüfen, ob die Wishlist korrekt geleert wird, wenn der Benutzer auf den "Clear Wishlist"-Button klickt.  
Eingabe: Der Benutzer klickt auf den Button "Empty Wishlist".  
Erwartetes Ergebnis: Alle Elemente in der Wishlist werden entfernt und die Wishlist wird als leer angezeigt.  

## 8. Hinzufügen eines Trips zur Wishlist
Ziel: Überprüfen, ob das Hinzufügen eines Trips zur Wishlist funktioniert.  
Eingabe: Der Benutzer klickt auf den Button "Add to Wishlist" für einen Trip.  
Erwartetes Ergebnis: Der Trip wird der Wishlist hinzugefügt, und der Trip erscheint in der angezeigten Liste der Wishlist.  

## 9. Entfernen eines Trips aus der Wishlist
Ziel: Überprüfen, ob das Entfernen eines Trips aus der Wishlist korrekt funktioniert.  
Eingabe: Der Benutzer klickt auf den "Delete Item"-Button, um einen Trip aus der Wishlist zu entfernen.  
Erwartetes Ergebnis: Der Trip wird aus der Wishlist entfernt und verschwindet aus der angezeigten Liste.  


# Backend-Tests: Erklärung

## 1. POST-Anfrage zum Hinzufügen eines Trips
Ziel: Überprüfen, ob die POST-Anfrage erfolgreich einen Trip hinzufügt.  
Eingabe: Der Benutzer sendet eine POST-Anfrage mit den Daten eines neuen Trips.  
Erwartetes Ergebnis: Der Trip wird erfolgreich zum Backend hinzugefügt und sollte in den zukünftigen GET-Anfragen sichtbar sein.  
<img width="622" alt="image" src="https://github.com/user-attachments/assets/ff212187-ae8e-4f97-a72e-9a2f67be7b5c" />  

## 2. PUT-Anfrage zum Aktualisieren eines Trips
Ziel: Überprüfen, ob die PUT-Anfrage korrekt funktioniert und die Daten eines bestehenden Trips aktualisiert werden.  
Eingabe: Der Benutzer sendet eine PUT-Anfrage, um einen bestehenden Trip mit neuen Daten zu aktualisieren.  
Erwartetes Ergebnis: Der Trip wird erfolgreich aktualisiert und die Änderungen werden bei zukünftigen GET-Anfragen korrekt angezeigt.  
<img width="616" alt="image" src="https://github.com/user-attachments/assets/5759ac79-ecc3-4a41-8a71-443abbf95118" />  

## 3. GET-Anfrage zum Abrufen eines Trips nach ID
Ziel: Überprüfen, ob die GET-Anfrage korrekt funktioniert, um einen Trip nach seiner ID abzurufen.  
Eingabe: Der Benutzer sendet eine GET-Anfrage mit einer spezifischen Trip-ID.  
Erwartetes Ergebnis: Die Anfrage sollte den Trip mit der entsprechenden ID zurückgeben, und alle Daten des Trips sollten korrekt sein.  
<img width="619" alt="image" src="https://github.com/user-attachments/assets/920a0d6c-c3ee-490b-9eaa-3332dfd0e818" />   

## 4. DELETE-Anfrage zum Löschen eines Trips
Ziel: Überprüfen, ob die DELETE-Anfrage korrekt funktioniert und einen Trip aus der Datenbank entfernt.  
Eingabe: Der Benutzer sendet eine DELETE-Anfrage mit der ID eines Trips, den er löschen möchte.  
Erwartetes Ergebnis: Der Trip wird erfolgreich gelöscht und sollte bei zukünftigen GET-Anfragen nicht mehr angezeigt werden.  
<img width="616" alt="image" src="https://github.com/user-attachments/assets/a5e15cc6-54ce-487d-82ef-426c55902ea8" />  

# Zusammenfassung:
Frontend-Tests überprüfen die Benutzerinteraktionen und die korrekte Anzeige von Daten auf der Benutzeroberfläche. Sie stellen sicher, dass die App richtig funktioniert, dass Benutzer mit der App interagieren können (z. B. durch das Hinzufügen und Entfernen von Trips) und dass die Anzeige korrekt ist.  
Backend-Tests stellen sicher, dass die API-Anfragen korrekt verarbeitet werden, dass Daten erfolgreich hinzugefügt, aktualisiert, abgerufen und gelöscht werden können.  
Dieses Testkonzept hilft dabei, die Qualität der Anwendung zu überprüfen und sicherzustellen, dass alle Kernfunktionen sowohl im Frontend als auch im Backend wie erwartet arbeiten.  