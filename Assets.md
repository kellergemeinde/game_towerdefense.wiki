[Zurück](https://github.com/kellergemeinde/game_towerdefense/wiki/Game-Design-Document-(GDD))

* 2D
   * Texturen
      * Umgebungstexturen
         * HDR
      * Objekttexturen
         * UI
         * Settings
         * UI mit den Einheiten die ich bauen kann
   * Texturen für 3D Objecte
* 3D
   * Unit List
      * Soldier
      * Miner
      * Archer
   * Environmental Art Lists
      * Lane
      * Ressource
      * Spawn (Keller)
      * Tower
      * Nebel 
* Sound
   * Style: Synthwave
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
         * UI Sounds
            * Anklicken
            * Starten
            * TODO...
* Code
   * Camera Controller	
   * UI
      * Steuerung
      * Werteübersicht (Benis des Spielers, Truppen usw.)
      * Lebensbalken und kleines Icon für Objekte
      * Truppen erstellung auswahl und Linien zuordnung
   * Einheiten Scripts
      * Angriff
      * Weg Finden und ordnen
      * Sterben
   * Türme Scripts
      * Feinde finden
      * Feinde angreifen
      * Sterben
   * Player Controller
   * Shield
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
