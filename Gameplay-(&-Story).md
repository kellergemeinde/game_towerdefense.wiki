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
   * Es wird immer 1vs1 gespielt, entweder gegen eine KI oder einen anderen Spieler. Das Ziel ist es den gegnerischen Keller einzunehmen. Der Spieler produziert Einheiten, Arbeiter, Bogenschützen und Krieger. Die Einheiten greifen zuerst die gegnerischen Einheiten und Türme an. In der Mitte der Map liegen Ressourcen, welche den Weg solange versperren bis sie abgebaut sind. Türme können von Fernkämpfern beseitigt werden, während Nahkämpfer direkt den Schild angreifen, dieser verbraucht mit jedem Treffer, den er abkriegt, Ressourcen des Verteidigenden bis diese auf einen Minimalwert (>0) gefallen sind. Sobald der Schild zerstört wurde, können die Einheiten in den gegnerischen Spawn eindringen und einnehmen, womit das Spiel beendet und gewonnen ist. Falls der Gegner noch Einheiten produziert, können diese den Spawn auch noch hinter dem Schild verteidigen. Upgrades für Rüstung, Leben, Bewegungsgeschwindigkeit und Schaden sind über das UI, für die Einheiten möglich. Die Upgrades kosten viele Ressourcen.

* Einheiten
   * Worker
      * Biographie:
      Eine wahre Fachkraft. Der Profi, den du dir die ganze Zeit gewünscht hast!
Steht zumindest in seiner Bewerbung und in seinem Facebook-Profil und wir wissen ja: was im Internet steht, muss stimmen!
Gib ihm 'ne Chance und 'nen Hammer.
Eine andere Wahl bleibt dir sowieso nicht, er war der einzige Bewerber.
      * Sayings:
         - Wörk Wörk
         - der Bergfried ist komplett.
         - Baustellen ohne Bier? Ernsthaft?
         - Welcher Spezialist hat denn diesen Plan entworfen?!
         - Das wird ein Meisterwerk
         - Stein auf Stein im Kellerheim.
   * Soldier
      * Biographie:
      Ein Soldat wie er im Buche steht! Nein, natürlich nicht was Disziplin, Training und Ehre angeht.
Aber hey, er hat ein ordentliches Kampfgewicht und kann stark zuschlagen. Er ist genau das, was man braucht, wenn man einen fremdem Keller einnehmen will!
      * Sayings:
         - HA! Das reicht für Frankreich!
         - Deus Vult!
         - Eine schöne Scheide! (falls Schwert)
         - Dfinitiv NSFL!
         - Hiebe statt Liebe!
         -Wenn Hass nicht hilft, versuch's mit mehr Hass!
   * Archer
      * Biographie:
      Er kennt sich aus mit Pfeil und Bogen!
Naja, zumindest weiß er, was das ist. Ja, er mag nicht beim ersten Schuss treffen und ja, auch nicht beim Zweiten, aber er liegt in deinem Budget. Besser als Nichts und im Keller ist es eng genug, sodass auch er trifft.
      * Sayings:
         - Beim ersten Versuch!
         - Aber nicht den Bogen überspannen...
         - Peng! Voll in die Fresse!
         - Treffer! Versenkt!
         - Headshot!
         - Komm bloß nicht näher
         - Eine armlänge Abstand
         - alle ballern keiner schießt