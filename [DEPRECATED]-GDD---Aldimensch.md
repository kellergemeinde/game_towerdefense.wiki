# **Kellermächte**
_Game Design Document_

*Revision: 1.0*

________________

*License*

-Diverse Gratis-Lizenzen für Unity, Blender etc.

________________
**0. Abstimmungs Ergebnisse**
   * Mix aus 2D & 3D, Lowpoly
   * Kleine Maps
   * Thema: Pr0, Unterirdisch, Industry
   * Style Einheiten: Pr0, Fantasy
   * Simple Turm & Einheiten Mechaniken ist erwünscht.
   * Simples Game Konzept ist erwünscht
   * Skillsystem: Truppenart übergreifend
   * Hauptgebäude soll angedeutet werden
   * Kamera ist frei drehbar
   * Story Progression: Aufeinanderfolgende Bosse
   * Spiellänge: 20 min.

* Alle Abstimmungsergebnisse (Stand 23.12.17, 23:40) wurden ins GDD mit eingebunden.


**1. Overview**

* Spielname: Kellermächte
* Genre: Echtzeit Strategie Spiel mit Tower-defence/-attack Aspekt.
* Das Basis Gameplay ist eine Kombination und Ableitung von folgenden Spielen:
   * [What the Hen!](https://youtu.be/zEDDZOmCT84?t=3m23s)
   * [Clash Royale](https://youtu.be/p9RVSkkJTgA)
* Thema, Setting, Story:
   * Wir schreiben das Jahr 2060, die Feministinnen haben alle wichtigen Positionen in Politik und Industrie übernommen. Unerwünschte Männer wurde das leben innerhalb der Stadt Oberfläche verboten. So entstand eine parallel Gesellschaft von sogenannten "Kellerkindern". Ohne Hoffnung vegetieren die Kellerkinder in ihre eigenen kleinen Welt, dem Pr0gramm. Ein komplexes Tunnel System aus alten U-Bahn trassen und Kellern. Dort ist der Administrator König und darf über alles bestimmen. Der Administrator wird von seinen Mods beschützt, besiege alle Mods und werde selbst zum Admin.
* Ziel: Erschaffe ein simples und erfrischendes Gamedesign für unsere Zielgruppe "Pr0gramm" User.

**2. Core Gameplay Mechanics**

* Spielfläche besteht aus Lanes (können mehr als 2 sein)
* Türme stehen an den Lanes
* Einheiten laufen auf den Lanes
![](https://i.imgur.com/iaIJosK.png)
* Einheiten werden nicht durch den Spieler kontrolliert
* Wenn sich Einheiten auf den Lanes treffen greifen sie sich Simultan an
* Türme greifen automatisch gegnerische Einheiten im Angriffsradius an
* Ein Marschall gibt an auf welchem Lane eine Einheiten läuft
* Der Spieler kontrolliert den Marschall
![](https://i.imgur.com/wmYtgzT.png)
* Benis Resourcen liegen auf dem Lanes
* Farmer bauen die Resource Benis ab
* Der Spieler kann einzelne Farmer zum nächsten Benis node senden um mehr Benis zu erhalten.
![](https://i.imgur.com/4sWnA64.png)

**3. Spiel Ablauf**