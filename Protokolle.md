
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



# Protokoll 22.05.2023

### 1. Teil Präsentation

Präsi: Daniel 

- Map libraries
- karte, Login, registrieren
- future work: 
   - über "MY" hovern/klicken, um zB. zu meinem Account kommen 
   - Tickets klicken, zu Tickets kommen / Tickets anzeigen 

- Markus hat ein Bild von dem in welche Richtung unsere Anwendung gehen soll. Findet ber Cool 🥇 

Mehmmet: 

hat eventlocation als Entity angelegt
- venue/event location sind Stammdaten (Vorschlag von Markus)
- freut ihn, wie wir hier vorgehen (prozessdurchlauf, mit event locations) - er würde: Phythpnscript schreiben, das einmal 30 daten der Events schreibt und (lokal) speichert also manuell eingespeist werden. 


"Großartig" 🥇

Sophia: Shoppingcart

zum nächsten Mal: 
- Tests für die Endpunkte
- Swagger Doku 


Elena: 

- Tickets-Design 
_ componenten erstellen


### Teil 2:

*Playtest:*

Anforderungen:

- Test plan erstellen 
   - wir fargen uns: was sind die wichtigsten Funktionen
- was ist unser USP
- DAS CORSTELLEN DAS UNSERE APP ABGRENZT VON ANDEREN
- KLEINER TESTLAUF ERSTELLEN 

- probant möchte testeen: einer erklärt in 30 sec.. worum gehts 


- gehe zur webseite
- registrire user
- ...

Tester sollte alleine den Testplan abarbeiten können 

z.B. mit der extravaganten Navigation über den Header 
das istein gutes Beispiel 

wenn wir sehen dass die leute das nicht checken, ist das das Feedback für uns noch mal zu überdenken... 



Diesen teil auch Protokollieren ("braucht 10 sec. um den richtigen Button zu finden") das heraus zu bekommen geht. es

ein testdurchlauf ca 5 min Dauer, nicht länger
durchlauf erhöhen, und zwei rechner hinstellen?

Umfrage:

Umfrage nach dem der playtest erfolgt ist
mit zettel und Stift oder google docs (zweiteres eher)

beispiel Frage: Wie gut ist die usability von 1 (schlecht) bis 10 (sehr gut) 

Ziel des Playtests: Funktioniert unsere Anwednung richtig?
- was ist wichtig an unserer App, funktioniren unsere Klick-wege 


wie gut konntest du ein ticket in den cart packen? 

wie gut hast du events gefunden

Wie gut kamst du mit der 3D Karte 

---

!! SEIT KREATIV !!



Chance auch zum Austauschen mit anderen Komolitonen 


tische bekommen wir um diese auch gestalten und kreativ auch vielleihcht zum thema 

sachen anbieten ,wie Kekse, also Interaktion auffordern 

team muss vollständig anwesend sein, haben einen Block für den wir uns entscheiden müssen
müssen auch in einem der anderen blöcke die anderen Projekte testen 


### 3. Teil was ist zu tun:

was ist für den Playtest wichtig, was muss fertig sein, 


- shoppingCart fertig 
- events werden auf der Landingpage werden angezeigt 
- 


Meetings vorbereiten - gemerched und läuft

Begriffe kennen

---

# Protokoll 05.06.2023

- gedanken um payment/payout prozess machen. -> doku


- UML diagramm in die doku packen

- Survey:
    - qualiaet gut
    - bisschen mehr fragen zu dem design

- Ticket QR code scannen

- Fokus auf playtest um raus zu finden wie gut unser Interface ankommt

- bis DO. testcases definieren


# Team Meeting 12.06.2023

- Rückblick Playtest

 Die Idee an sich funktioniert, der Ansatz ist erfolgreich

für die nächste Woche:

FRONTEND

- abrunden durch feedback, wie wenn man etwas in den Warenkorb legt, es angezeigt wird, dass etwas im Warenkorb ist
- eventuell log in für Organizer
- Bild für Dokumentation, wo findet man was?

- contunes integration?

- läuft nicht local (Kriterium zur abgabe erfüllt)

- Abgabe Veranstaltung 13.07 und 14.07 (Donnerstag -12:15 oder Freitag - 14:15) einen Tag aussuchen und Slot buchen - vollen tag dann da sein an dem man Vorträgt


25 min - 5 min  Q&A

19.07 Entgülzige Abgabe

Wiki vollständig - App klickbar etc. 

# Meeting 19.06.2023

Vorstellung: My-Page

Vorstellung: der verwendeten Thechniken

Vorstellung: Ticket-seite

Vorstellung: QR-Code-Scanner

TO DO:
 - sehen dass man eingelogged ist
 - order history 
 - uuid-Überlegung (QR-Cdoe-Überlegung)

swagger Doku 

tools die aus code ne swagger dokumentation ?
swagger ui

TO DO Nächste woche:

showcase
order history 
logged in status 


# Meeting 26.06.2023

- QR-CODE SCAN CHECK 
- Design Überarbeitung 
- Angemeldet-STATUS CHECK 

Abschlusspräsentation 
ToDo: 
- Bild und Texteinhalt anpassen 
- Bugs fixes
- Grob Inhaltsverzeichnis für die Präsentation erstellen.  

