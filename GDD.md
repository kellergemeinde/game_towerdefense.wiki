# **Kellermächte**
_Game Design Document_

*Revision: 1.1.0*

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
   * pr0gramm-troops
   * fantasy world (Underground & Industrial)
   * Tiles aus denen die Welt generiert wird - Für die erste Umsetzung nur Quadratische
   * Viele realtime Lichter und eine etwas dunkle Karte
   * Truppen und Türme beleuchten die Karte 
   * Truppen sind Fantasy Figuren und Pr0 bezogen

* Core Gameplay Mechanics Brief
   * Jeder Spieler hat einen Keller (Spawn), welcher Einheiten (für +) produziert
   * Diese Einheiten bauen Rohstoffe auf der Karte ab, ebenfalls Benis (+)
   * Zwischen den Kellern befindet sich drei lanes in dem das eigentliche Spiel stattfindet
   * Die Mitte der Map wird durch eine vertikale Ader durchzogen auf der die Ressource Benis verteilt ist
   * Um über eine lane zum Gegner zu gelangen muss zuerst sämtlicher Benis auf der lane abgebaut werden
   * Benis wird auf jeder lane nach und nach wieder aufgefüllt
   * Der Keller beider Spieler besitzt drei Türme 
   * Türme dienen als effektivere Verteidigung als Truppen, sind aber dafür auch stationär
   * Jeder Spieler baut Einheiten welche, Ressourcen abbauen, gegnerische Einheiten töten, Gebäude zerstören und den 
     gegnerischen Keller einnehmen
   * Ist der gegnerische Keller eingenommen hat man das Spiel gewonnen
   * ![](https://cdn.discordapp.com/attachments/393826565496111114/398189874441748490/000Uberblick.png)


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
      * Thematik des Spiels bezieht sich alleine auf die Meme-Welt des Imageboards, andere Einflüsse ergeben sich daraus.



________________


## 3. What sets this project apart?
   * Es ist besser
   * Es ist nicht zu groß
   * Naja irgendwas müssen wir machen
   * Man kann es seiner Mutter zeigen


* Core Gameplay Mechanics (Detailed)
   * Labyrinth/Spielfläche
      * 3D
   * Einheitenbewegung
      * Truppen können sich in den Gängen frei bewegen
         * Manuell steuerbar
         * Durch die Truppe wählt ein Verhaltensmuster bei einer Collision mit einem anderen Einheit, Turm oder Erz (Ressourcenabbau (und transport), Flucht, Aggressiv, Passieren lassen von anderen Truppen)
      * Alle Einheiten verfügen über die einfachen Verhaltensmuster
      * Später sollen die Einheite eine gewisse Selbstständigkeit und Eigenheit bekommen
   * Truppenkampf
      * Schaden, Leben, Rüstungspunkte (Schadensverminderung durch Rüstung a la Starcraft: 1 Rüstungspunkt = 1 weniger Schaden pro Treffer)
      * Truppen werden langsamer bei Schaden, dies soll eine Flucht erschweren
      * Heilung existiert erstmal nicht im Spiel
      * In der ersten Umsetzung existiert nur Nahekampf 
   * Einheiten
      * Einheiten haben die Werte Leben, Schaden, Abbaugeschwindigkeit+Bewegungsgeschwindigkeit, Rüstung (und Tragekapazität)
      * Verschiedene Einheitentypen existieren mit unterschiedlichen Fähigkeiten und Kosten
         * Typen
            * Abbauer (Worker)
            * Kämpfer (Soldier)
               * “Berserker” (Berserker)
               * “Tank”
      * Einheiten spawnen immer aus dem Keller
   * Türme
      * Türme können auf erhöhtem Terrain platziert werden, welche sich auf jeder Tile befinden
      * Türme müssen durch anwesende Arbeiter gebaut werden, der Arbeiter bleibt danach im Turm (Baugeschwindigkeit 5 Sek), der Arbeiter ist in dieser Zeit angreifbar und bei einem sterben wird kein Turm erstellt
      * Türme haben die Werte Schaden und Reichweite und beschießen feindliche Truppen und Türme 
      * Tower Focus (first)
   * Ressourcenabbau und Verwaltung
      * Arbeiter bauen Plus ab
         (* Dieses muss erst zum Keller geliefert werden - Zweiter Entwicklungsschritt)
   * Mehrspieler/KI
      * Wahlweise Spiel gegen Mehrspieler oder KI (oder beides)
         * Lan/Internet

________________


## 4. Story and Gameplay
* Story (Brief)
   * Dicke schwitzende Klischeepr0grammer wurden in Fantasiefiguren verwandelt und kämpfen nun wie gewonnt um den Titel der lebenden Legende!


* Story (Detailed)
   * Es war einmal vor einer gar nicht allzu langen Zeit auf dem Imageboard pr0gramm.com ...
   * /Go into as much detail as needs be/
   * /Spare no detail/
   * /Use Mind Mapping software to get your point across/


* Gameplay (Brief)
   * <The Summary version of below>


* Gameplay (Detailed)
   * Die Spieler versuchen durch geschicktes Ressourcen und Einheitenmanagement die Oberhand zu gewinnen. Hierzu bauen sie den Aufgaben passende Einheiten und geben ihnen (eventuell) selbst direkte Befehle oder Patterns, nach denen sie sich verhalten sollen. Alternativ haben die Einheiten zu Beginn feste Patterns. Die Spieler benötigen Interfaces, um sich über ihre Truppen zu informieren, Lebensanzeige etc. 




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
   * Environmental Art Lists
      * Felsklotz #1
      * Felsklotz #2
      * Keller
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