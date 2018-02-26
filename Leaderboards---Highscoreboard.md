# **Scoreboard / Highscoreboard**
____________________________________

**1. Scoreboard (Party, das typische <TAB> Scoreboard)**
 * Benötigt wird hierzu ein (Immediate User Interface)
   * Standard Scoreboard, nicht overkill (ich bin diesbezüglich der falsche Ansprechpartner^^)
     * Es gibt bestimmt dafür schon fertige Frameworks! (Einfach mal bei Github schauen, kenne nur welche für C / C++)
   * Refreshed pro Frame
   * Section für Daten (Spieler, Score, Kills, Deaths, Benis ?) 
 * Server -> Client Verhältnis (damit man sein Scoreboard nicht cheaten kann)
   * Json ?
 * Funktionalität evtl. über Entities?
    * Eigenes Attribut bei Gegner Entity sowie Local player
     * Möglicher Pseudo:
    
`if(enemyTower.destroyed(player1))
        player.Score += enemyTowerenemyTower.getScore()`
____________________________________

**2. Highscoreboard (Globale Highscoreliste)**
 * Eigene Datenbank ?
 * Auch hier ein Server -> Client Verhätnis
   * Vielleicht ebenfalls mit Json?