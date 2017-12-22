# Anwesenheit
* Fkscorpion
* Aldimensch
* Kossinator
* bl4ack
* dornhoeschen
* Garegos
* Michael
* Janoush
* SchmidtsKeller
* Sentoris
* Fionera
* TomDerSaucenKoch
* Whup
* Zellor2

# Schriftführung
* Kossinator

# Zusammenfassung
In dieser Besprechung sollen offene technische und story-spezifische Fragen gestellt werden um initale Issues für die Entwicklung zu erstellen. Fragen sind in Reihenfolge der Besprechung gelistet.

# Notizen
* Contribution-Guidelines
* Code-of-Conduct
* Licence
* Registry Pattern
* Pair Programming

# Fragen
## Technisches
### Soll ein globaler Namespace für alle Scripte verwendet werden?
- Ja, der verwendete Namespace heißt `Project`.

### Sollen Behaviour in sich geschlossen sein?
- Ja, zusätzliche wir ein Wiki-Eintrag mit `Best-Practices` erstellt.

### Standard Ordner-Struktur
- Wird erstellt. Ein Wiki-Eintrag wird zum besserem Verständnis erstellt.

### Soll es einen zentralen Game-Controller geben?
- Ja, soll es.

### Wie sollen `Controller` im Namespace organisiert werden?
- Die Controller sollen nach dem Beispiel `Project.Camera.CameraController` erstellt werden.

### Unter welcher Lizenz wird entwickelt?
- Zur Auswahl stehen gegenwärtig: `MIT`, `Apache 2.0`, `CLA`, `CAA`.
- Dornhoeschen wird sich damit beschäftigten.

### Wie umfangreich sollten Issues sein?
- Issues sollten als Paket aus mehreren zusammen hängenden Aufgaben erstellen.
- Kategorien mit vielen Issues werden in separaten Projekten gebündelt.

### Wie viele Informationen sollten / müssen in einem Issue enthalten sein?
- Akzeptanz Kriterien sollten definiert werden.
- `User-Story` definieren oder `Task-Liste` beifügen.

### Welches Schema für Beschriftung soll genutzt werden.
* `Group: Title` oder `[Group] Title`
* Es wurde sich für `Group: Title` entschieden.

### Welche Kriterien sollte es für Reviews geben?
* Mindestens 2 Reviews und erfolgreicher Builds.
* Dornhoeschen wird sich mit der Konfiguration beschäftigen.

### Eigenes Event-System um auf UI Elemente zu binden?
* Ja, ist gewünscht.

### Soll ein Wrapper für Input implementiert werden?
* Ja, ist gewünscht.

### Wie wird das UI organisiert?
* Interface Elemente werden in einzelnen `Prefabs` gepflegt.
* Ein UI-Controller sollte implementiert werden.

### Soll Networking implementiert werden?
* Ja, soll es.

### Über welche Library soll das Networking implementiert werden?
* `UNet` + dedizierter Server

### Soll eine simple KI implementiert werden?
* Ja, soll es.

### Sollen Bewegungen über eigene Algorithmen erledigt werden Untiy's `NavMesh`?
* Es soll initial über `NavMesh` umgesetzt werden.

### Was soll zur Entscheidungsfindung verwendet werden?
* `Finite-State-Maschine` oder `Behavior Tree`?
* Es wird eine `Finite-State-Maschine` implementiert.

### Soll `Multi-Threading` implementiert werden?
* Nein, für den Anfang werden `Coroutinen` verwendet.
* `Multi-Threading` kann nachträglich implementieren, bei Bedarf.

### Soll es prozedurale Funktionalitäten haben?
* Ja, das Spielfeld soll später prozedural generiert werden.
* Rohstoff-Verteilung

### Soll das Spiel mehrsprachig sein oder nicht?
* Mehrsprachigkeit soll eingebunden werden, allerdings für den Start nur mit einer Sprache.

## Story & Gameplay