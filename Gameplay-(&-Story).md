[Zurück](https://github.com/kellergemeinde/game_towerdefense/wiki/Game-Design-Document-(GDD))

* Story (Brief)
   * Pr0gramm-setting: Dicke schwitzende Klischeepr0grammer wurden in Fantasiefiguren verwandelt und kämpfen nun wie gewohnt um den Titel der lebenden Legende!
* Story (Detailed)
   * pr0gramm-setting: Die Spieler bekämpfen sich aus ihren Kellern (Spawn) heraus, aus welchen die Spielfiguren per Aufzug auf das Schlachtfeld getragen werden und dort auf ihrer zugewiesenen Lane Benis (Ressourcen) abbauen.
* Gameplay (Brief)
   * Einheiten erstellen und den Lanes zuweisen
   * Danach führen sie den Abbau und Angriff automatisch durch
   * Einheiten bauen Ressourcen in der Mitte der Map ab
   * Einheiten bekämpfen gegnerische Einheiten
   * Einheiten bekämpfen Türme und Schilde
   * Gegnerischer Spawn wird eingenommen
* Gameplay (Detailed)
   * Es wird immer 1vs1 gespielt, entweder gegen eine KI oder einen anderen Spieler. Das Ziel ist es den gegnerischen Keller einzunehmen. Der Spieler produziert Einheiten, Arbeiter, Bogenschützen und Krieger. Die Einheiten greifen zuerst die gegnerischen Einheiten und Türme an. In der Mitte der Map liegen Ressourcen, welche den Weg solange versperren bis sie abgebaut sind. Türme können von Fernkämpfern beseitigt werden, während Nahkämpfer direkt den Schild angreifen, dieser verbraucht mit jedem Treffer, den er abkriegt, Ressourcen des Verteidigenden bis diese auf einen Minimalwert (>0) gefallen sind. Sobald der Schild zerstört wurde, können die Einheiten in den gegnerischen Spawn eindringen und einnehmen, womit das Spiel beendet und gewonnen ist. Falls der Gegner noch Einheiten produziert, können diese den Spawn auch noch hinter dem Schild verteidigen. Upgrades für Rüstung, Leben, Bewegungsgeschwindigkeit und Schaden sind über das UI, für die Einheiten möglich. Die Upgrades kosten viele Ressourcen. Beobachtet wird das ganze Spiel von Oben in einer leichten Neigung. Dies wird durch eine Drohne serialisiert. Der Spieler sitzt dabei im Keller (Spawn) und steuert diese.

* Objects
   * [Worker](https://github.com/kellergemeinde/game_towerdefense/wiki/Worker)
   * [Soldier](https://github.com/kellergemeinde/game_towerdefense/wiki/Soldier) 
   * [Archer](https://github.com/kellergemeinde/game_towerdefense/wiki/Archer) 
   * [Tower](https://github.com/kellergemeinde/game_towerdefense/wiki/Tower)       
   * [Ressource](https://github.com/kellergemeinde/game_towerdefense/wiki/Ressource)
   * [Base](https://github.com/kellergemeinde/game_towerdefense/wiki/Base)
   * [Drohne](https://github.com/kellergemeinde/game_towerdefense/wiki/Gameplay:-Drohne-(Kamera))