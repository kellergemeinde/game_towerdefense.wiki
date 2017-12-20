# **Kellermächte**
_Game Design Document_

*Revision: 1.0.2*

________________

*License*

-Diverse Gratis-Lizenzen für Unity, Blender ec.

________________

**1. Offene Punkte**

**2. Overview**

* Theme / Setting / Genre

* Core Gameplay Mechanics Brief

* Targeted platforms

* Monetization model (Brief/Document)

* Project Scope

* Influences (Brief)

* The Elevator Pitch

* Project Description (Brief)

* Project Description (Detailed)

**3. What sets this project apart?**

* Core Gameplay Mechanics (Detailed)

**4. Story and Gameplay**

* Story (Brief)

* Story (Detailed)

* Gameplay (Brief)

* Gameplay (Detailed)

**5. Assets Needed**

* 2D

* 3D

* Sound

* Code

* Animation

**6. Schedule**

* Prototyp Spielfeld und Objekte

* Erstellung von UI, Objekten, Sounds und Einbindung dieser

* Abschluss des Kernspiels

* Erstellung zusätzlicher Features

________________
## 1. Offene Punkte
* Lobby System
   * Design

* External Producer finden

________________
## 2. Overview

* Theme / Setting / Genre
   * Tower Defense
   * Echtzeit-Strategie
   * pr0gramm-setting


* Core Gameplay Mechanics Brief
   * Jeder Spieler hat einen Keller (Spawn), welcher Einheiten produziert
   * Zwischen den Kellern befindet sich ein “Labyrinth” in dem das eigentliche Spiel stattfindet
   * Die Einheiten bauen Ressourcen (Plus) ab und versuchen gegnerische Keller zu erobern[a]
   * Türme dienen als effektivere Verteidigung als Truppen, sind aber dafür auch stationär


* Targeted platforms
   * Windows
   * Mac
   * Linux


* Monetization model
   * Keine Monetarisierung
   * Projekt wird Open Source


* Project Scope 
   * Game Time Scale
      * Geldkosten: 0€
      * Zeitkosten: ca. ein Monat Gesamtzeit
   * Team Size
      * Audio Team
         * Astartas
            * Lead Audio
      * Design Team
         * DezzArt
            * Lead Designer
         * Sentoris
            * Lead Designer
      * Artist Team
         * Nalwynn
            * Lead Artist
         * Thyrean
            * Co-Lead Artist
      * Coding Team
         * Ramón
            * Multiplayer
            * Code Review
         * Alexander
            * Lead Programmer
      * Producer
         * dornhoeschen
         * Phil
      * Creative Director
         * Schmidt
         * Zellor
      * External Producer
         * ?
   * Keine Kosten für Lizenzen, Hardware, sonstiges


* Influences (Brief)
   * pr0gramm
      * Website
      * Thematik des Spiels bezieht sich alleine auf die Meme-Welt des Imageboards, andere Einflüsse ergeben sich daraus.


* The Elevator Pitch
A one sentence pitch for your game
/Pretend that you are pitching your game to an executive in an elevator.  You have less than 60 seconds./
(siehe Core Gameplay Mechanics)
* Project Description (Brief)
(Two-Three paragraph description)


* Project Description (Detailed)
Das Spiel Kellermächte wird über Discord als Kommunikationsmedium und github als Aufgabenboard umgesetzt. Jegliche Arbeit basiert auf freiwilliger Basis und wird nach Scrum umgesetzt. Es wird keine festen Phasen geben, da Arbeitszeiten und Aufgabenannahme willkürlich von den Projektteilnehmern  bestimmt werden. 






________________


## 3. What sets this project apart?
   * Reason #1
   * Reason #2
   * Reason #3
   * Reason #4


* Core Gameplay Mechanics (Detailed)
   * Labyrinth/Spielfläche
      * 3D
   * Einheitenbewegung
      * Truppen können sich in den Gängen frei bewegen
         * Manuell steuerbar
         * Verschiedene einfache Verhaltensmuster (Ressourcenabbau und transport, Patroullie, Evasive/Defensive/Aggressive Verhaltensmuster)
      * How it works /Describe in 2 Paragraphs or less/[b]
   * Truppenkampf
      * Einheiten bekämpfen sich bei Aufeinandertreffen
      * Schaden, Leben, Rüstungspunkte (Schadensverminderung durch Rüstung a la Starcraft: 1 Rüstungspunkt = 1 weniger Schaden pro Treffer)
      * How it works /Describe in 2 Paragraphs or less/
   * Einheiten
      * Einheiten haben die Werte Leben, Schaden, Abbaugeschwindigkeit, Bewegungsgeschwindigkeit, Rüstung und Tragekapazität
      * Verschiedene Einheitentypen existieren mit unterschiedlichen Fähigkeiten und Kosten
         * -Liste mit Typen-[c]
            * Arbeiter[d]
            * Kämpfer
               * “Berserker”
               * “Tank”
            * Fernkämpfer[e]
               * Schwach, primärer Zweck sollte Beseitigung von Türmen sein
      * Einheiten spawnen immer aus dem Keller
      * Einheitenupgrades?
   * Türme
      * Türme können auf erhöhtem Terrain platziert werden[f]
      * Türme müssen durch anwesende Arbeiter gebaut werden (Baugeschwindigkeit vs instant Bau?)
      * Türme haben die Werte Schaden, Frequenz und Reichweite und beschießen feindliche Truppen (mit Minus)
      * Verschiedene Turmvarianten?
      * Turmupgrades?
      * Tower Focus (first/last/Strong)
      * How it works /Describe in 2 Paragraphs or less/
   * Ressourcenabbau und Verwaltung
      * Arbeiter bauen Plus ab
         * Dieses muss erst zum Keller geliefert werden
      * Blus wird als Benis (digital) gespeichert
      * How it works /Describe in 2 Paragraphs or less/
   * Mehrspieler/KI
      * Wahlweise Spiel gegen Mehrspieler oder KI (oder beides)
         * Lokaler Multiplayer/Lan/Internet
         * Steuerung bei lokalem Multiplayer
________________




## 4. Story and Gameplay
* Story (Brief)
   * Dicke schwitzende Klischeepr0grammer bekämpfen sich von ihrem Keller aus in einem Meme-War auf dem Imageboard pr0gramm


* Story (Detailed)
   * Es war einmal vor einer gar nicht allzu langen Zeit auf dem Imageboard pr0gramm.com ...
   * /Go into as much detail as needs be/
   * /Spare no detail/
   * /Use Mind Mapping software to get your point across/


* Gameplay (Brief)
   * <The Summary version of below>


* Gameplay (Detailed)
   * Die Spieler versuchen durch geschicktes Ressourcen und Einheitenmanagement die Oberhand zu gewinnen. Hierzu bauen sie den Aufgaben passende Einheiten und geben ihnen (eventuell) selbst direkte Befehle oder Patterns, nach denen sie sich verhalten sollen. Alternativ haben die Einheiten zu Beginn feste Patterns. Demnach findet das meiste Gameplay über die UI statt, Ausnahmen sind Turmplatzierungen und Einheitenbefehle. Die Spieler benötigen Interfaces, um sich über ihre Truppen zu informieren, sei es per Hover in einem (Truppen)kaufmenü als Truppeninfo oder das konkrete Truppenobjekt. [g]




________________


## 5. Assets Needed
* 2D
   * Texturen
      * Umgebungstexturen
         * Böden
         * Himmel
         * Sichtbegrenzung (optional)
      * Objekttexturen
         * Hindernisobjekte
         * Keller
         * Plusressource
         * Minusprojektile
      * UI
         * Settings
         * UI mit den Einheiten und Gebäuden die ich bauen kann
   * <etc.>


* 3D
   * Character List
      * Einheit #1
      * Einheit #2
      * Einheit #3
      * etc.
   * Environmental Art Lists
      * Felsklotz #1
      * Felsklotz #2 
      * Keller
      * etc.


* Sound
   * Sound List (Ambient)
      * Hintergrundmusik (loop bar mit Intro/Outro Sequenz)
      * Main Thema für das Menü. 
      * Angespannte (Dynamische Clips je nach szene / stimmung ) Version kurz vor dem Sieg eines Spielers?
      * Atmo Loop (kann möglw. auch in Hintergrundmusik untergebracht werden)
   * Sound List (Player)
      * Sound List (Player)
         * Einheiten
            * Bewegung
            * Rohstoffabbau
            * Treffer erhalten
            * Kampf
            * Tod
            * Spawn
            * Tier Upgrade?
            * Ggf. random sounds um die abwechslung zu wahren
         * Turm
            * Schuss
            * Treffer erhalten
            * Zerstörung
            * Bau
            * Tier Upgrade?


* Code
   * Einheiten Scripts
      * KI
   * Türme Scripts
      * KI
   * Player Pawn
   * Player Controller
   * Ambient Scripts (Runs in the background)
      * Physics
   * Spieler KI


* Animation
   * Environment Animations 
      * Example
      * etc.
   * Character Animations 
      * Keller
         * Einheitenspawn
      * Einheit
         * Kampfanimation
         * Bewegungsanimation
         * Abbauanimation
         * Bauanimation des Arbeiters 
      * Turm
         * Schussanimation
         * Geschützdrehung
         * Aufbauanimation des Turms
         * Feueranimation für beschädigte Türme

________________

## 6. Schedule
* Prototyp Spielfeld und Objekte
   * Dauer: 3-4 Tage
      * Map mit Kellern und Labyrinth existiert
      * Bewegbare Einheiten und Türme sind erstellt
      * Kampf und Abbausystem rudimentär implementiert


* Erstellung von UI, Objekten, Sounds und Einbindung dieser
   * Dauer: Eine Woche
      * Menü und Bedienoberfläche für Spieler
      * Graphische Objekte für Einheiten, Türme und Terrain
      * Sounds für die häufigsten Events
      * Anbindung und Test der Sounds und Objekte im Spiel


* Abschluss des Kernspiels
   * Dauer: 2-4 Wochen
      * Generelle Spielbarkeit des Spiels ist erreicht
      * Einheitenbewegung funktioniert reibungslos
      * Einheiten- und Spieler-KI ist funktional
      * Einbindung der Sounds und Grafiken ist optimiert


* Erstellung zusätzlicher Features
   * Undefinierte Dauer
      * Verwirklichung zusätzlicher Ideen
      * “Quality of Life” Verbesserungen
      * Etc.
[a]Sprich es gibt ein Game Over für Spieler?
Oder werden Ressourcen geplündert?

Bitte detaillierte version verfassen!
[b]Vorschlag: Würde den typischen RTS Kampf verwenden. Ergo, Truppen greifen Ziele in Reichweite an und verursachen abhängig von eigenen und gegnerischen Attributen Schaden/Effekte. Kompletter Verzicht auf RNG.
[c]Vorschlag: Truppenbonus ab gewisser anzahl von z.b. 5 (erhöhte geschwindigkeit, mehr shcaden,...)
[d]Vorschlag: Eine schnelle, schwache Einheit, die zum flankieren oder schnellem Abfangen feindlicher Truppen genutzt werden soll.
[e]Vorschlag 2 Arten Fernkämpfer:
-Normaler "Bogenschütze" für Einheitenkampf mit seeeehr wenig Schaden an Türmen, Autofokus liegt auch auf Einheiten
-Kanone für die Türme mit Multiplikator Schaden auf Türme
Autofokus auf Türme und falls sie manuell umgestellt wird auf Einheiten zu schießen als breites Projektil in engem Gang mit Friendly Fire
[f]Vorschlag:Eventuell könnte man Mauern in den "Schluchten" errichten um die Bewegungen des Gegners zu lenken, bzw auszubremsen.
[g]Bitte nicht beschreiben was RTS ist. Für die erste phase reicht aus zu beschreiben was der Spieler machen soll, in stichpunkten.
So das aus diesen stichpunkten Pre-Alpha game elemente erstellt werden können.