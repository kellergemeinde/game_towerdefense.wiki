[Zurück](https://github.com/kellergemeinde/game_towerdefense/wiki/Game-Design-Document-(GDD))

* Es stellt eine Testphase dar um zu sehen wie viele Arbeitsstunden wir umgesetzt bekommen pro Tag
* Core Gameplay Mechanics (Detailed)
   * Spielfläche
      * 3D
      * 2 Bases 
      * 5 Lanes auf der die Einheiten laufen
      * Jede Base hat auf jeder Trennwand der Lanes einen Turm
   * Einheitenbewegung
      * Truppen laufen über die ihnen zugewiesene Lane
         * Nicht manuell steuerbar
         * Truppen können angreifen, Ressourcen abbauen und den gegnerischen Keller einnehmen
   * Truppenkampf
      * Schaden, Leben, Rüstungspunkte (Schadensverminderung durch Rüstung a la Starcraft: 1 Rüstungspunkt = 1 weniger Schaden pro Treffer)
   * Einheiten
      * Einheiten haben die Werte Leben, Schaden, Abbaugeschwindigkeit+Bewegungsgeschwindigkeit, Rüstung 
      * Verschiedene Einheitentypen existieren mit unterschiedlichen Fähigkeiten und Kosten
         * Typen
            * Abbauer (Worker)
            * Soldat (Melee)
            * Schütze (Ranged)
   * Türme
      * Türme schießen auf die dichteste gegnerische Einheit
      * Sind seit Beginn da und können nicht gebaut werden
   * Ressourcenabbau und Verwaltung
      * Jede Einheit kann Ressourcen abbauen, Arbeiter bauen allerdings am schnellsten ab
   * Mehrspieler/KI
      * Wahlweise Spiel gegen Mehrspieler oder KI (oder beides)
         * Internet