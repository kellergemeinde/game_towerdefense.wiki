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

# Zusammenfassung

# Notizen
* Contribution-Guidelines
* Code-of-Conduct
* Licence
* Registry Pattern
* Pair Programming

# Fragen
Soll ein globaler Namespace für alle Scripte verwendet werden?
- Ja der Namespace ist "Project".

Sollen Behaviour in sich geschlossen sein?
- Ein Wiki-Eintrag mit Best-Practice ist erwünscht.

Ordner-Struktur
- Wird erstellt. Ein Wiki-Eintrag wird für zur Erläuterung wird erstellt.

zentraler Game-Controller
- Wird angelegt.

Controller
- Beispiele 
`Project.Camera.Controller`, `Project.Terrain.Controller`, `Project.Controller`
`Project.Camera.CameraController`, `Project.Terrain.TerrainController`, `Project.ProjectController`

Unter welcher Lizenz wird entwickelt?
- MIT
- Apache 2.0
- CLA
- CAA
- Dornhoeschen wird sich damit beschäftigten.

Wie umfangreich sollten Issues sein?
- Issues sollten als Paket aus mehreren zusammen hängenden Aufgaben erstellen.
- Kategorien mit vielen Issues werden in separaten Projekten gebündelt.

Wie viele Informationen sollten / müssen in einem Issue enthalten sein?
- Akzeptanz Kriterien sollten definiert werden.
- `User-Story` definieren oder `Task-Liste` beifügen.

Welches Schema für Beschriftung soll genutzt werden.
* `Group: Title` oder `[Group] Title`
* Es wurde sich für `Group: Title` entschieden.

Welche Kriterien sollte es für Reviews geben?
* Mindestens 2 Reviews und erfolgreicher Builds.
* Dornhoeschen wird sich mit der Konfiguration beschäftigen.

Eigenes Event-System um auf UI Elemente zu binden?
* Ja, ist gewünscht.

Soll ein Wrapper für Input implementiert werden?
* Ja, ist gewünscht.

Wie wird das UI organisiert?
* Interface Elemente werden in einzelnen Prefabs gepflegt.
* Ein UI-Controller sollte implementiert werden.

Soll Networking implementiert werden?
* Ja, soll es.

Soll eine simple KI implementiert werden?
* Ja, soll es.