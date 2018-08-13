[Zurück](https://github.com/kellergemeinde/game_towerdefense/wiki/Game-Design-Document-(GDD))

* Core Gameplay Mechanics (Detailed)
   * Spielfläche
      * 3D
      * 2 Bases 
      * 5 Lanes auf der die Einheiten laufen
      * Jede Base hat auf jeder Trennwand der Lanes einen Turm
   * Einheitenbewegung
      * Truppen laufen über die ihnen zugewiesene Lane
         * Nicht manuell steuerbar
         * Truppen können angreifen, Ressourcen abbauen und die gegnerische Basis einnehmen
   * Truppenkampf
      * Schaden, Leben, Rüstungspunkte (Schadensverminderung durch Rüstung a la Starcraft: 1 Rüstungspunkt = 1 weniger Schaden pro Treffer)
   * Einheiten
      * Einheiten haben die Werte Lauftempo, Rüstung, Verteidigungswert, Angriffschaden, Anfriffstempo, Angriffsreichweite 
      * Verschiedene Einheitentypen existieren mit unterschiedlichen Fähigkeiten und Kosten
         * Typen
            * Abbauer (Worker)
            * Soldat (Melee)
            * Schütze (Ranged)
            * Unterstützer (Buffer)
   * Türme
      * Türme schießen auf die dichteste gegnerische Einheit
      * Sind seit Beginn da und können nicht gebaut werden
   * Ressourcenabbau und Verwaltung
      * Jede Einheit kann Ressourcen abbauen, Arbeiter bauen allerdings am schnellsten ab
   * Mehrspieler/KI
      * Wahlweise Spiel gegen Mehrspieler oder KI (oder beides)
         * Internet