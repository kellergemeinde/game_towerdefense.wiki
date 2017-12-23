Ein Git Tutorial anhand von [SmartGit](http://www.syntevo.com/smartgit/)

### 1. Download & Install [SmartGit](http://www.syntevo.com/smartgit/)

### 2. Open Git Shell: Menu > Tools > Open Gitshell
   <a href="https://raw.githubusercontent.com/kellergemeinde/game_towerdefense/master/docs/git_tutorial/open_shell.png"> <img src="https://github.com/kellergemeinde/game_towerdefense/blob/master/docs/git_tutorial/open_shell.png" width="100%"></a>

### 3. Generate SSH Key [More Info](https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/)
   <a href="https://raw.githubusercontent.com/kellergemeinde/game_towerdefense/master/docs/git_tutorial/gitshell.png"><img src="https://github.com/kellergemeinde/game_towerdefense/blob/master/docs/git_tutorial/gitshell.png" width="100%"></a>

   1. `ssh-keygen -t rsa -b 4096 -C "your_email@example.com"`

      Ersetze "your_email@example.com" durch deine GitHub EMail Adresse

   2. `Enter a file in which to save the key (/c/Users/you/.ssh/id_rsa):[Press enter]`

   3. `Enter passphrase (empty for no passphrase): [Type a passphrase]`<br>
      `Enter same passphrase again: [Type passphrase again]`

### 4. Upload Key to GitHub
   1. Key auf Festplatte suchen C:/Users/YOURNAME/.ssh/id_rsa.pub

      ACHTUNG: Der Key ohne .pub Endung ist der Private Key und sollte niemals herausgegeben werden

   2. "id_rsa.pub" mit Editor öffnen und Inhalt kopieren

   3. Public Key auf Github registrieren: Profile > Settings > SSH Keys

      Der Name ist frei wählbar - Am besten den Rechnernamen

      Key Inhalt einfügen aus "id_rsa.pub" Datei -> Speichern

### 5. Clone Repo: Menu > Repository > Clone...
   1. Open Clone Dialog

   2. Repository URL "git@github.com:kellergemeinde/game_towerdefense.git"
      <a href="https://raw.githubusercontent.com/kellergemeinde/game_towerdefense/master/docs/git_tutorial/clone.png"><img src="https://github.com/kellergemeinde/game_towerdefense/blob/master/docs/git_tutorial/clone.png" width="100%"></a>

   3. Clonen
      <a href="https://raw.githubusercontent.com/kellergemeinde/game_towerdefense/master/docs/git_tutorial/cloning.png"><img src="https://github.com/kellergemeinde/game_towerdefense/blob/master/docs/git_tutorial/cloning.png" width="100%"></a>

### 6. Neuen Branch anlegen
   <a href="https://raw.githubusercontent.com/kellergemeinde/game_towerdefense/master/docs/git_tutorial/addbranch.png"><img src="https://github.com/kellergemeinde/game_towerdefense/blob/master/docs/git_tutorial/addbranch.png" width="100%"></a>

   Der Branchname sollte das Issue auf Github referenzieren oder eine aussagekräftigen Namen haben

   <a href="https://raw.githubusercontent.com/kellergemeinde/game_towerdefense/master/docs/git_tutorial/newbranch.png"><img src="https://github.com/kellergemeinde/game_towerdefense/blob/master/docs/git_tutorial/newbranch.png" width="100%"></a>

### 7. Änderungen durchführen
   <a href="https://raw.githubusercontent.com/kellergemeinde/game_towerdefense/master/docs/git_tutorial/changes.png"><img src="https://github.com/kellergemeinde/game_towerdefense/blob/master/docs/git_tutorial/changes.png" width="100%"></a>

### 8. Änderungen markieren und Commit -> Aussagekräftige Nachricht für Commit
   <a href="https://raw.githubusercontent.com/kellergemeinde/game_towerdefense/master/docs/git_tutorial/markchanges.png"><img src="https://github.com/kellergemeinde/game_towerdefense/blob/master/docs/git_tutorial/markchanges.png" width="100%"></a><br>
   <br>
   <a href="https://raw.githubusercontent.com/kellergemeinde/game_towerdefense/master/docs/git_tutorial/commit.png"><img src="https://github.com/kellergemeinde/game_towerdefense/blob/master/docs/git_tutorial/commit.png" width="100%"></a><br>
   <br>
   <a href="https://raw.githubusercontent.com/kellergemeinde/game_towerdefense/master/docs/git_tutorial/commitmessage.png"><img src="https://github.com/kellergemeinde/game_towerdefense/blob/master/docs/git_tutorial/commitmessage.png" width="100%"></a>

### 9. Branch Pushen
   <a href="https://raw.githubusercontent.com/kellergemeinde/game_towerdefense/master/docs/git_tutorial/push.png"><img src="https://github.com/kellergemeinde/game_towerdefense/blob/master/docs/git_tutorial/push.png" width="100%"></a>

### 10. Compare & PullRequest > Pullrequest erstellen

    <a href="https://raw.githubusercontent.com/kellergemeinde/game_towerdefense/master/docs/git_tutorial/comparepr.png"><img src="https://github.com/kellergemeinde/game_towerdefense/blob/master/docs/git_tutorial/comparepr.png" width="100%"></a><br>
<br><a href="https://raw.githubusercontent.com/kellergemeinde/game_towerdefense/master/docs/git_tutorial/pr.png"><img src="https://github.com/kellergemeinde/game_towerdefense/blob/master/docs/git_tutorial/pr.png" width="100%"></a>

### 11. Wait for Review & Continues Integration to approve your changes
<a href="https://raw.githubusercontent.com/kellergemeinde/game_towerdefense/master/docs/git_tutorial/reviewci.png"><img src="https://github.com/kellergemeinde/game_towerdefense/blob/master/docs/git_tutorial/reviewci.png" width="100%"></a>

### 12. Auf Master wechseln > und von Punkt 6 wieder anfangen