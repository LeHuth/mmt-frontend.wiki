
# Protokoll vom 24.04.23

Anwesenheit:<br> Sophia Corell,<br> Daniel Mühlbayer,<br> Elena Witecka,<br> Mehmet Fatih Yilmaz, <br>Leonard Huth

---

### Allgemeiner Ablauf der Termine:

- <b>Vorbereitet kommen<b>
- Code fertig zusammengeführt
- "Im Termi sitztn und nicht wissen, wie Merge Conflicts zu lösen sind ist nicht akzeptabel"
- Am besten vor dem Termin zusammen setzten

### Agenda:

1. Teil des Termins (ca. 20 Min): Präsentation des Erarbeiteten
2. Teil (ca. 20 Min):
3. Teil (ca. 20 Min): Planung für nächsten Sprint

---

### Best Practices 

- <b>KOMMUNIKATION IM TEAM<b>
- Probleme sofort ansprechen
- Probleme auch mit dem Dozenten besprechen<br>
- "Try-And-Error-Mentalität"
- "Vegas-Regel" - Was in Vegas passiert, bleibt in Vegas
- Terminabstimmung
- Festgehalten entweder Montags 12:15 oder Montags 16 Uhr

### Orga

- Mehmet ist Kontaktperson zwischen dem Team und dem Dozenten<br>
- Mehmet schickt Bestätigungsmail mit finalem Termin an Dozenten
- Zum Projekt und dessen Struktur<br>

---

### Doku/Wiki

- Team vorstellen
- Entwickler Doku
- was wird verwendet
- Step-by-step Anleitung für Techstack
- keine txt Datei mit API Beschreibung etc.


### Nächste Aufgaben:

- Techstack aufsetzen -> jeder im Team kann arbeiten
- Grundstruktur Doku (Meeting-Doku / Tech-Doku)
- Erste Mockups/ Skizzen in Doku
- Architektur - Backend / Datenbank -> kommuniziert mit -> Frontend
- Erste Tickets angelegt in Meilensteine aufgeteilt
- Releaserythmus


# Protokoll vom 08.05.2023

Anwesenheit:<br> Sophia Corell,<br> Daniel Mühlbayer,<br> Elena Witecka,<br> Mehmet Fatih Yilmaz, <br>Leonard Huth



## 1. Teil Präsentation des Erarbeiteten 

 - Frontend -> Daniel und Elena Login/Register und Landingpage

 - Backend -> Leonard
     ° Problem: Bilder/ Image in der Datenbank ablegen<br>
     ° Lösung mit Google-irgendwas... <br>
     ° Min-IO - alles auf eigener Infrastruktur hosten <br>
     °


- Backend -> Sophia<br>
     ° User-Controller, - Model, -Router<br>
     ° Ticket-Controller, -Model, -Router<br>


### Anregungen: 
 - ERM-Model erstellen - skizzieren<br> 
 - Beispiel Tools ERM-Model/ Daten-Model: Draw io
 - Angebot von Markus Review von einem Daten-Model für nächsten Termin
 - Sicherheitsaspekte auf jeden fall beachten (Passwort vergessen, erst Mail und darüber Passwort zurücksetzten etc.)
   ° die Wichtigsten Sicherheitsaspekte

### Aufgaben für nächste Woche:
 - wenn Fronend aufgerufen wird direkt ins Backend geschikt
 - Backend und Frontend sind aus den Flitterwochen zurück 
 - schickt der Server Text oder Error Codes Überlegen (Thema Sprachen)
 - Releaserhythmus
 - 

 ### was ist nächste Woche fertig?
 - shopping cart / Authentifizierung
 - middleware (man kann sich nicht ausloggen ohne laufende Session etc)
 - Testing (User...)
 - Frontend 
 - (ERM...)


# Protokoll 15.05.2023

### 1. Teil - zeigen was Erarbeitet wurde 

- ERM-Model (Sophia)

- Backend und Frontend sprechen mit einander (Leo)

- Releaserhythmus: alle zwei Wochen (TO DO)
(CI- contunues integration und continues devolement) - 
- pipeline ...? sind die Tests durchgelaufen - ist die Pipeline durchgelaufen ..

- haben wir übersicht über codecoverage? - sollen wir vielleicht machen?
- Backendtests testen richtig die API nicht nur Unit-Tests


### bis Playtest (KW 22/23)

- unsere Idee sollte erkennbar und präsentierbar sein
- deswegen vorher auch einmal Release, damit Fehler vorher aufkommen und bearbeitbar sind
- erstmal funktionieren, bovor super schick ...
- im Team priorisieren was wollen wir zeigen/ was muss funktionieren 


### Aufgaben für die nächste Woche:

- Das was Leo gebastelt hat hat soll so umgesetzt werden mit den Designs die im Endeffekt verwenden wollen
- Frontend: Startseite: muss in die Richtung gehen, so wie wie wir es final haben  wollen
- SopCart wie Startseite
- Bilder hochladen muss funktionieren
- Suche für Events und User ( das man als Admin Usre suchen kann) Events im Frontend

---

Markus dazu:

- ich als User muss benutzten können - Admin muss nicht bis playtest Event anlegen können ->
- als Enduser muss ich Seite und deren Main-Funktionen benutzten können

-> darauf konzentrieren dass man sachen in den Shoppincart machen kann -> 

DEMO FERTIG MACHEN !! 

- die Seite und anhand dessen wirklich zeigen was implementiert ist und demonstrieren kann was erarbeitet wurde, nicht im Code zeigen 




### TO DO

- Tests in die Entwickler Doku - wie werden die Tests ausgelöst? 
- Post man zum testen bevor automatisierte Tests implementiert sind und funktionieren (insomnia/ Postman ...)


Markus: Design soll in die Richtung gehen, in die wir gehen wollten 
- App soll in ne Richtung gehen, dass wir aus User sicht in einen Vortschritt gehen (Benutzbarkeit!)
- swagger Doku (?) - tooling drum herum 
- mehr austauschen im Team als Anregung



