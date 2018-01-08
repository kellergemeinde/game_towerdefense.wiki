# **Kellermächte**
_Game Design Document_

*Revision: 1.1.1*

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

* Offene Stellen
   * External Producer 
   * Lead Artist
   * Marketing / PR
   * Human Resources (HR)

________________
## 2. Overview

* Theme / Setting / Genre
   * Tower Defense / moba / strategy
   * Echtzeit-Strategie
   * pr0gramm-setting
   * fantasy world (Underground & Industrial)
   * Tiles aus denen die Welt generiert wird - Für die erste Umsetzung nur Quadratische
   * Viele realtime Lichter und eine etwas dunkle Karte
   * Truppen und Türme beleuchten die Karte 
   * Truppen sind Fantasy Figuren

* Core Gameplay Mechanics Brief
   * Jeder Spieler hat einen Spawn (Keller), welcher Einheiten für Ressourcen (Benis) produziert
   * Diese Einheiten bauen Rohstoffe auf der Karte ab, eben jene Ressourcen
   * Zwischen den Spawns befinden sich drei (bzw. mehrere) Lanes, in denen das eigentliche Spiel stattfindet
   * Die Mitte der Map wird durch eine vertikale Ader durchzogen auf der die Ressource verteilt ist
   * Um über eine Lane zum Gegner zu gelangen, müssen zuerst sämtliche Ressourcen auf der Lane abgebaut werden
   * Die Ressourcenader wird auf jeder Lane nach und nach wieder aufgefüllt
   * Die Spawns beider Spieler besitzen auf jeder Wand, welche die Lanes umschließen, einen Turm
   * Türme dienen als effektivere Verteidigung als Truppen, sind aber dafür auch stationär
   * Jeder Spieler baut Einheiten welche, Ressourcen abbauen, gegnerische Einheiten töten, Gebäude zerstören und den 
     gegnerischen Spawn einnehmen
   * Ein Schild hindert gegnerische Truppen am direkten Durchbruch zum Spawn, dieser wird mit Benis gespeist
   * Ist der gegnerische Spawn eingenommen hat man das Spiel gewonnen
   * ![](https://cdn.discordapp.com/attachments/393826565496111114/398189874441748490/000Uberblick.png)
   * Legende:  1)Keller 2)Turm 3)Schild 4)Benisressource 5)Spielfeld
            


* Targeted platforms
   * Windows
   * Mac
   * Linux
   * (Mobile 👍)
   * (Web)

* Monetization model
   * LOOT BOXEN !!!!
   * Crowdfunding
   * Projekt wird Open Source

* Project Scope 
   * Game Time Scale
      * Geldkosten: 0€
      * Zeitkosten: ca. ein Monat Gesamtzeit (Neue Zeitplanung drei Monate)
   * Team
      * Audio Team
         * Astartas
            * Lead Audio
      * Design Team
         * DezzArt
            * Lead Designer
         * Sentoris
            * Lead Designer
      * Artist Team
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
         * HenrySchnee
         * Phil
      * Creative Director
         * Schmidt
         * Zellor
      * External Producer
         * ?
      * Marketing
         * ?
      * HR
         * ?
   * Keine Kosten für Lizenzen, Hardware, sonstiges


* Influences (Brief)
   * pr0gramm
      * Website
      * Thematik des Spiels bezieht sich auf die Meme-Welt des Imageboards, andere Einflüsse ergeben sich daraus.



________________


## 3. What sets this project apart?
   * Es stellt eine Testphase dar um zu sehen wie viele Arbeitsstunden wir umgesetzt bekommen pro Tag

* Core Gameplay Mechanics (Detailed)
   * Spielfläche
      * 3D
      * 2 Bases 
      * 3 Lanes auf der die Einheiten laufen
      * Jede Base hat auf jeder Trennwand der Lanes einen Turm
   * Einheitenbewegung
      * Truppen laufen über die ihnen zugewiesene Lane
         * Nicht manuell steuerbar
         * Truppen können angreifen, Ressourcen abbauen und den gegnerischen Keller einnehmen
   * Truppenkampf
      * Schaden, Leben, Rüstungspunkte (Schadensverminderung durch Rüstung a la Starcraft: 1 Rüstungspunkt = 1 weniger Schaden pro Treffer)
   * Einheiten
      * Einheiten haben die Werte Leben, Schaden, Abbaugeschwindigkeit+Bewegungsgeschwindigkeit, Rüstung (und Tragekapazität)
      * Verschiedene Einheitentypen existieren mit unterschiedlichen Fähigkeiten und Kosten
         * Typen
            * Abbauer (Worker)
            * Kämpfer (Soldier)
            * Bogenschütze (Archer)
   * Türme
      * Türme schießen auf die dichteste gegnerische Einheit
   * Ressourcenabbau und Verwaltung
      * Jede Einheit kann Ressourcen abbauen, Arbeiter bauen allerdings am schnellsten ab
   * Mehrspieler/KI
      * Wahlweise Spiel gegen Mehrspieler oder KI (oder beides)
         * Lan/Internet

________________


## 4. Story and Gameplay
* Story (Brief)
   * Pr0gramm-setting: Dicke schwitzende Klischeepr0grammer wurden in Fantasiefiguren verwandelt und kämpfen nun wie gewonnt um den Titel der lebenden Legende!


* Story (Detailed)
   * pr0gramm-setting: Die Spieler bekämpfen sich aus ihren Kellern (Spawn) heraus, aus welchen die Spielfiguren per Aufzug auf das Schlachtfeld getragen werden und dort auf ihrer zugewiesenen Lane Benis (Ressourcen) abbauen.


* Gameplay (Brief)
   * Einheiten erstellen und den Lanes zuweisen
   * Einheiten bauen Ressourcen in der Mitte der Map ab
   * Einheiten bekämpfen gegnerische Einheiten
   * Einheiten bekämpfen Türme und Schilde
   * Gegnerischer Spawn wird eingenommen


* Gameplay (Detailed)
   * Es wird immer 1vs1 gespielt, entweder gegen eine KI oder einen anderen Spieler. Das Ziel ist es den gegnerischen Keller einzunehmen. Der Spieler produziert Einheiten, Arbeiter, Bogenschützen und Krieger. Die Einheiten greifen zuerst die gegnerischen Einheiten und Türme an. In der Mitte der Map liegen Ressourcen, welche den Weg solange versperren bis sie abgebaut sind. Türme können von Fernkämpfern beseitigt werden, während Nahkämpfer direkt den Schild angreifen, dieser verbraucht mit jedem Treffer, den er abkriegt, Ressourcen des Verteidigenden bis diese auf einen Minimalwert (>0) gefallen sind. Sobald der Schild zerstört wurde, können die Einheiten in den gegnerischen Spawn eindringen und einnehmen, womit das Spiel beendet und gewonnen ist. Falls der Gegner noch Einheiten produziert, können dise den Spawn auch noch hinter dem Schild verteidigen. Durch ein gewonnenes Spiel, gegen einen anderen Spieler, erhöht sich der eigene ELO-Wert, verliert man so sinkt der ELO-Wert (ELO-Werte werden in der Cloud gespeichert).



________________


## 5. Assets Needed
* 2D
   * Texturen
      * Umgebungstexturen
         * HDR
      * Objekttexturen
         * UI
         * Settings
         * UI mit den Einheiten und Gebäuden die ich bauen kann
   * Texturen für 3D Objecte

* 3D
   * Unit List
      * Soldier
      * Miner
      * Archer
   * Environmental Art Lists
      * Lane
      * Ressource
      * Spawn (Fantasy: - /pr0gramm: Keller)
      * Tower 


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
   * Player Controller
   * Ambient Scripts (Runs in the background)
      * Physics
   * Gegner KI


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
      * Map mit Kellern existiert
      * Bewegbare Einheiten und Türme sind erstellt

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

Vorschlag: Würde den typischen RTS Kampf verwenden. Ergo, Truppen greifen Ziele in Reichweite an und verursachen abhängig von eigenen und gegnerischen Attributen Schaden/Effekte. Kompletter Verzicht auf RNG.
Vorschlag: Truppenbonus ab gewisser anzahl von z.b. 5 (erhöhte geschwindigkeit, mehr shcaden,...)
Vorschlag: Eine schnelle, schwache Einheit, die zum flankieren oder schnellem Abfangen feindlicher Truppen genutzt werden soll.
Vorschlag 2 Arten Fernkämpfer:
-Normaler "Bogenschütze" für Einheitenkampf mit seeeehr wenig Schaden an Türmen, Autofokus liegt auch auf Einheiten
-Kanone für die Türme mit Multiplikator Schaden auf Türme
Autofokus auf Türme und falls sie manuell umgestellt wird auf Einheiten zu schießen als breites Projektil in engem Gang mit Friendly Fire
Vorschlag:Eventuell könnte man Mauern in den "Schluchten" errichten um die Bewegungen des Gegners zu lenken, bzw auszubremsen.
Bitte nicht beschreiben was RTS ist. Für die erste phase reicht aus zu beschreiben was der Spieler machen soll, in stichpunkten.
So das aus diesen stichpunkten Pre-Alpha game elemente erstellt werden können.