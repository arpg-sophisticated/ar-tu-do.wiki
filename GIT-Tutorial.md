# GIT Workshop

**Sorry. this is for internal usage and only available in german.**

## Definition Revision

Stellt immer den Stand zu einem bestimmten Commit dar. Commits sind global über alle Branches, auch wenn sie nicht jeden Branch betreffen. **HEAD** ist immer die aktuellste Version.

## Vorab

Lernt den Umgang mit
* VIM
* Bash Skripten
* diff und patch solltet ihr euch ansehen

Es lohnt sich. Wer mit vim nicht klarkommt, sollte statt dessen immer nano in diesem Tutorial nutzen.

## SSH Key

Weil einfacher. Generiert (falls ihr noch keinen habt) und hinterlegt einen SSH Schlüssel in GitHub:

`ssh-keygen`

Ihr solltet ihn mit einem Kennwort sichern. Einfach den Anweisungen folgen. Anschließend geht ihr in eure GitHub Settings und hinterlegt euren öffentlichen Schlüssel, wenn ihr Standardpfade ausgewählt habt, kommt ihr da so dran:

    cat ~./ssh/id_rsa.pub

Der Schlüssel kann unter:
* Settings
* SSH and PGP Keys
* New SSH Key

hinterlegt werden.

**WICHTIG: Der SSH Schlüssel besteht aus 2 Teilen, der Datei id_rsa (privat) und id_rsa.pub. Die erste Datei sollte gut gesichert werden (sowohl gegen Verlust, als auch gegen Diebstahl).**

## SSH Schlüssel ins Hauptrepository

**Ab hier gehe ich davon aus, dass ihr in ein geeignetes Spiel-Verzeichnis gewechselt seid.**

Ich werde alle Schlüssel die ich dort finde beim Überarbeiten des OS auf dem Auto zum Login freischalten. Als kleine Übung, quasi zum warm machen, laden wir den mal ins Hauptrepo hoch. Ihr könnt natürlich auch mehrere Schlüssel dort ablegen (ich habe z.B. pro Gerät mit dem ich arbeite einen). 

Als erstes legt ihr euch über Github einen eigenen Branch mit eurem Namen an. Meiner heißt 'marcel-common'.

Dann holen wir das Hauptrepo:

    git clone git@github.com:arpg-sophisticated/ar-tu-do.git

Falls ihr es schon auf eurem Rechner habt, dann geht in das Verzeichnis und macht ein Update. Sollte man eigentlich immer als erstes machen, wenn man mit der Arbeit anfängt:

    git pull

Jetzt holen wir den branch und wechseln in diesen, dabei bitte den Namen entsprechend ersetzen:

    git fetch origin marcel-common
    git checkout marcel-common

Wir kopieren den Schlüssel in das Verzeichnis, dabei sollte NAME passend gewählt werden:

    cd ar-tu-do/ssh
    cp -a ~/.ssh/id_rsa.pub ./NAME.pub

Bitte achtet darauf, dass die Datei die Endung '.pub' hat, sonst nimmt kein Skript die später nicht auf. Nun fügen es wir dem REPO hinzu, machen einen commit und pushen das auf den Server.

    git add NAME.pub
    git commit -m "SSH Schlüssel Workshop, also irgendwas sinnvolles"
    git push

Jetzt ist euer Schlüssel für mich im Repo, aber in eurem Branch bereitgestellt. Damit das in den Master kommt, letzt ihr jetzt über Github einen Pull-Request an. Dazu wechselt ihr in Github auf euren Branch. Dann rechts daneben auf 'New pull request'. Dann müsst ihr als Base Repository unseres auswählen. Dann einen netten Kommentar rein und auf Create Pull Request. Sagt mir eben bescheid, ich übernehme das in den Master. Sobald ich das übernommen habe, könnt ihr dem Master ein Update verpassen:

    git checkout master
    git pull

Ich hinterlege aber nur auf Anfrage auf dem Auto (oder werde es automatisieren, daher die Bitte mit der Endung), zeige euch aber sehr gerne wie das geht:

### SSH Schlüssel auf Rechner hinterlegen:

Auf dem Rechner, von dem aus zugegriffen werden soll, muss die Datei id_rsa in den Ordner ~/.ssh/, dabei muss sie eurem Benutzer gehören und nur für den auch lesbar sein:

    chmod 600 ~/.ssh
    chmod 600 ~/.ssh/id_rsa

Auf dem Ziel-System muss im Verzeichnis des Users, mit ihr zugreifen wollt, der öffentliche Schlüssel in die Datei:

    ~/.ssh/authorized_keys

Auch diese Datei sollte nur für den User beschreibar sein:

    chmod 644 ~/.ssh/authorized_keys

## Was ist hier passiert?

Den Teil mit den Branches machen wir später. Vorerst ist folgendes wichtig:

### clone 

Hiermit legt ihr eine lokale Kopie des Repositorys an. Wenn keine weitere Optionen mitgegeben werden, dann wird der Branch 'master' kopiert. Auf Branches gehen wir noch ein. 

### pull

Dieser Befehl synchronisiert eure lokale Kopie mit der Serverversion. Hierbei kann es zu Konflikten kommen auf die wir später noch eingehen.

### add

Hiermit werden Änderungen bzw. Dateien oder Ordner für den nächsten Commit vorgemerkt. Als Parameter kann ein Verzeichnis oder einzelne Dateien angegeben werden. Verzeichnisse werden dann immer rekursiv auf Änderungen überprüft.

Mit TAB kann man übrigens sehr komfortabel die Dateien finden, die für einen commit in Frage kommen. Ferner kann man sich mit dem Befehl

    git status

eine Liste der vorgemerkten und nicht aufgenommenen Änderungen relativ zum aktuellen Pfad zeigen lassen.

### commit

Sofern ihr Änderungen mit add vorgemerkt habt, könnt ihr sie damit in eurer lokalen Kopie committen.

    git commit

Zeigt euch, sofern ihr etwas mit add vorgemerkt habt, eine entsprechende Liste an mit Änderungen die dabei sind, aber auch Dateien, die nicht im commit enthalten sind. Wichtig: Immer eine sinnvolle Message ganz oben hinterlegen (mehr dazu später).

Im obigen Beispiel haben wir es uns einfach gemacht und direkt die Message mit dem Parameter '-m' mitgegeben. Sollte man nur machen, wenn man genau weiß, was man eigentich mit add in der Queue hat.

### push

Damit übertragt ihr die Änderungen final auf den Server, oder genauer, die Remote Kopie eures Branches. Im obigen Beispiel machen wir das direkt mit dem Master. Das war dann auch das einzige mal, bei dem wir in unserem Hauptprojekt direkt auf Master pushen. 

Das sind die ganz einfachen Basics. Wir spielen jetzt jeder ein wenig in einem eigenen Repo, wir wollen ja nichts kaputt machen.

## Zeit zum Spielen

### Repository anlegen

Wir werden alle im Rahmen des Workshops ein eigenes kleines Respository anlegen, damit wir uns vorerst nicht in die Quere kommen:
- In GitHub unsere Organisation auswählen und rechts oben 'NEW' auswählen
- Als Namen wählen wir etwas in der Art workshop-NAME (für das Tutorial verwende ich 'marge'). Initialisiert es einfach mit einem README.

### Lokal klonen und einfaches adden

Holen wir uns mal unser neues Repo:

    git clone git@github.com:arpg-sophisticated/workshop-marge.git
    cd workshop-marge

Hier haben wir die README.md, ändern wir mal was in der Datei. Anschließend schauen wir uns mal den Status an:

    git status

    Auf Branch master
    Ihr Branch ist auf demselben Stand wie 'origin/master'.
    
    Änderungen, die nicht zum Commit vorgemerkt sind:
      (benutzen Sie "git add <Datei>...", um die Änderungen zum Commit vorzumerken)
      (benutzen Sie "git checkout -- <Datei>...", um die Änderungen im Arbeitsverzeichnis zu verwerfen)
    
	    geändert:       README.md
    
    keine Änderungen zum Commit vorgemerkt (benutzen Sie "git add" und/oder "git commit -a")

Alles klar, also machen wir mal ein add der Datei
    git add README.md
    git status

    Auf Branch master
    Ihr Branch ist auf demselben Stand wie 'origin/master'.
    
    Zum Commit vorgemerkte Änderungen:
      (benutzen Sie "git reset HEAD <Datei>..." zum Entfernen aus der Staging-Area)
    
    	geändert:       README.md

Wunderbar, hauen wir mal ein bisschen Zeug ins Verzeichnis:

    mkdir dir-a dir-b dir-c
    touch dir-a/a1 dir-a/a2 dir-b/b1 dir-b/b2 dir-b/b3

Wir wollen alles in unser repo haben, also 

    git add .

Legen wir mal noch eine Datei dazu

    touch dir-a/a3

Mit `git status` können wir nun sehen was Sache ist:

    Auf Branch master
    Ihr Branch ist auf demselben Stand wie 'origin/master'.
    
    Zum Commit vorgemerkte Änderungen:
      (benutzen Sie "git reset HEAD <Datei>..." zum Entfernen aus der Staging-Area)
    
    	geändert:       README.md
    	neue Datei:     dir-a/a1
    	neue Datei:     dir-a/a2
    	neue Datei:     dir-b/b1
    	neue Datei:     dir-b/b2
    	neue Datei:     dir-b/b3
    
    Unversionierte Dateien:
      (benutzen Sie "git add <Datei>...", um die Änderungen zum Commit vorzumerken)
    
    	dir-a/a3

Was fällt auf: Obwohl wir ein `git add .` gemacht haben, ist das Verzeichnis dir-c nicht dabei. **Weil es leer ist**. Leere Verzeichnisse kommen ohne Tricks nicht in den commit. 

### ignore

Angenommen wir wollen diese letzte Datei nie commiten. Wir können natürlich immer aufpassen ;) Aber dann können wir auch kein add mehr rekursiv nutzen ... doof. Dafür gibts ignore Dateien. Legen wir mal eine an:

    echo "a3" > dir-a/.gitignore
    git add ./dir-a/.gitignore

Im status wird uns diese Datei jetzt nicht mehr angezeigt. Sie wird fortan ignoriert. Man kann natürlich auch reguläre Ausdrücke nutzen um Dateien mit bestimmten Namen zu ignorieren:

    touch dir-c/c1 dir-c/sgdsfg.tmp dir-c/dsgdsgf.tmp
    echo "./*.tmp" > dir-c/.gitignore
    git add dir-c/.gitignore

Mann kann auch ganze Verzeichnisse ignorieren:

    mkdir dir-d
    touch dir-d/d1
    echo "./dir-d" > .gitignore
    git add .gitignore

Ein paar Anmerkungen:
* Die ignore-files sollten mit in den commit, wirken aber sobald sie existieren (also schon vor dem add)
* Ich halte es so, dass ich immer Dateien mit einer eigenen ignore-Datei im jeweiligen Verzeichnis ausschließe, man kann natürlich auch ganze Pfade angeben, aber dann wird es mit der Zeit unübersichtlich. Die Angaben wirken rekursiv. Daher stehen immer die './' vor den Angaben. Das wird besonders mächtig, wenn man reguläre Ausdrücke benutzt:

    echo "1.temp" >> .gitignore

Sorgt dafür, dass Dateien (oder Ordner) mit dem Namen '1.temp' unter der Struktur, in der die ignore Datei liegt, niemals im Repo landen. 

    echo "./1.temp" >> .gitignore

Ignoriert es nur im aktuellen Ordner und 

    echo "*.temp" >> .gitignore

Alle Dateien mit der Endung '.temp'. Weitere Kombinationen sind denkbar, spiel einfach damit. Meine Struktur sieht gerade so aus:

    ./dir-c
    ./dir-c/dsgdsgf.tmp
    ./dir-c/sgdsfg.tmp
    ./dir-c/c1
    ./README.md
    ./dir-d
    ./dir-d/d1
    ./dir-b
    ./dir-b/b3
    ./dir-b/b1
    ./dir-b/b2
    ./dir-a
    ./dir-a/a1
    ./dir-a/a3
    ./dir-a/a2

Einfach mal adden, commiten und auf den Server:

    git add .
    git commit -m "lalala"
    git push

### commit messages

Da man pro Sommit nur eine Message scheibt, sollten die Commits möglichst klein gehalten werden. Ein commit ist immer genau für eine Sache da! Die Message sollte immer eine ganz kurze Beschreibung enthalten, **WAS** gemacht wurde (siehe History bei der alten PG). Änderungen im Code kann man sich mit git ansehen, braucht keiner hinterlegen. Zudem kann ein Issue adressiert werden.

### linking issues (and pull requests)

Wichtige Links:
* [[ https://help.github.com/en/github/managing-your-work-on-github/closing-issues-using-keywords ]]
* [[ https://help.github.com/en/github/writing-on-github/autolinked-references-and-urls ]]

Was machen wir jetzt, wenn wir eine Issue abarbeiten wollen? Hierfür legen wir mal eine an (in eurem Repo, nicht wie ich depp im richtigen ;) - Name irgendwas mit Workshop - mein Issue bekommt die Nummer #5). Jetzt ändere ich was an einer Datei, will aber nur referenzieren - dann schreibe ich einfach #1 mit in die commit message rein:

    vim README.md (und dann lalalalala)
    git add README.md
    git commit -m "#1 lalalala gemacht"
    git push

Jetzt kann man das in dem Issue sehen. Bin ich mir sicher, dass ich damit das Issue gelöst habe, kann ich auch das machen:

    vim README.md (und dann nochmal irgendwas)
    git add README.md
    git commit -m "closed #1 noch was gemacht"
    git push

Damit wird das issue direkt geschlossen. Das geht jetzt nur, weil wir im Master arbeiten. Ist man in einem branch, passiert das erst beim merge (kommt noch). Details findet man in den Links.

### log

Mit `git log` kann ich mir immer die letzten commits anzeigen lassen (und die commit ID). Man kann auch Dateien oder Ordner angeben um die Informationen einzugrenzen.

### diff

Ohne weitere Parameter zeit einem `git diff` alle Abweichungen vom aktuellen Stand zum letzten Commit im Code an. Auch hier kann man es mit Datei- oder Ordnernamen eingrenzen. Es geht aber auch mehr: Mit git log kann man sich ja die letzten Commit-IDs holen, die kann man hier verwenden:

    git diff <COMMITID>

Zeigt mir alle Änderungen von dieser ID bis zum aktuellen Stand. Auch das kann man wieder um Datei- oder Ordnernamen ergänzen.

    git diff 83b37ea04b9b0d758f41ef90fd6f636f0c38f5bb README.md

Zeit alle Änderungen seit der angegebenen ID:

    diff --git a/README.md b/README.md
    index 8b847ae..8776693 100644
    --- a/README.md
    +++ b/README.md
    @@ -1,2 +1,12 @@
     # workshop-marge
     workshop-margeaaaaaaaa
    +aaaa
    +
    +
    +aaa
    +aaaa
    +
    +
    +sssdsd
    +
    +aa

### tags

Links:
* [[ https://git-scm.com/book/de/v1/Git-Grundlagen-Tags ]]

Ein Tag ist im Prinzip ein commit mit Name. Sagen wir ich habe in meinem Projekt die Version 1.0 fertig und will sie auch so nennen. Ich schaue mir erstmal meine aktuellen Tags an

    git tag

Hier herrscht gähnende Leere. Also ein neues rein:

    git tag -a v1.0 -m "Kluge beschreibung"
    git tag

Jetzt kann ich meine Tag sehen. Laden wir es hoch.

    git push origin v1.0

Tags sollten wir sehr sparsam verwenden, zumal sie global über alle Branches angelegt werden. Sie stellen im Prinzip einen Commit mit Namen für das gesamte Repository dar.

### pull

Ich erwähnte ja, das man zum einen eigentlich nicht direkt am Master arbeitet, zum anderen immer erst mal ein pull machen sollte, wenn man anfängt. Wer mit mehrere Leuten am selben Branch oder mit mehrere Maschinen arbeitet, dem kann es passieren, dass es beim pull zu Konflikten kommt. Hier mal am Beispiel pull. Hier hat ein Schelm etwas geändert und gepusht, während ich auch an der Datei gearbeitet habe:

    git pull
    ....
    error: Ihre lokalen Änderungen in den folgenden Dateien würden durch den Merge
    überschrieben werden:
	    README.md
    Bitte committen oder stashen Sie Ihre Änderungen, bevor Sie mergen.
    Abbruch

3 Möglichkeiten:
- Arbeitet man mit branches, kann man es mit `git mergetool` mergen. Out of scope. Details hier: [[https://gist.github.com/karenyyng/f19ff75c60f18b4b8149]]
- Stashen unserer Änderungen in einen neuen Branch. Auch jetzt out of Scope. Details: [[ https://git-scm.com/docs/git-stash ]]
- Unsere lokalen Änderungen wegwerfen mit reset.

### reset

Am Beispiel der README.md geht das mit einer Datei per checkout der HEAD Revision:

    git checkout HEAD -- README.md
    git pull

Und schon haben wir wieder die Serverversion. Hierbei gehen natürlich alle lokalen Änderungen an unserer Datei verloren. Will man **ALLES** in der lokalen Kopie zurücksetzen, dann geht das mittels

    git reset --hard
    git pull

Dann ist ALLES wieder auf dem Serverstand.

#### Konflikte allgemein

Durch gemeinsames Arbeiten können alle möglichen Konflikte auftreten und das können wir jetzt hier nicht behandeln. Ich schlage vor, dass ihr mich ein Problemen mit pull oder push einfach anhaut, wir lösen das gemeinsam und als kleinen Lerneffekt kann der Betroffene das ja hier dokumentieren.

### checkout

Links:
* [[https://opensource.com/life/16/7/how-restore-older-file-versions-git]] 

Damit kann man, neben branches, auch ältere Versionen einer Datei holen:

    git checkout HEAD filename

Holt die aktuellste Version von filename. Statt HEAD kann man natürlich auch eine bestimmte commit ID einsetzen (siehe log).

### branch

Um sich möglichst wenig in die Quere zu kommen, sollten Branches erstellt werden. Das kann man zum Beispiel machen wenn man (oder mehrere) z.B. an einem bestimmten Feature arbeiten möchte - dann wäre das ein Branch der von einer Gruppe genutzt wird. 

Für alles andere sollten sich einzelne Personen jeweils einen eigenen Branch anlegen. In dem kann jeder in Ruhe für sich arbeiten und sobald etwas fertig ist (Fehler weg, neues Feature, allgemeine Geilheit erlangt), wird es in den Master gepullt. Am Master selbst wie NIE NIE NIE direkt gearbeitet. Der Master stellt immer eine konsistente, im besten Falle komplett lauffähige Version der Software dar. (Das Auto wird i.d.R. immer den Master benutzen, bzw. man kann auch dort problemlos einen Branch laden und den testen, bevor wir den in den Master kippen.) 

Für alles weitere zieht ihr euch jetzt mal eine Kopie meines Trees:

    git clone git@github.com:arpg-sophisticated/workshop-marge.git
    cd workshop-marge

und lasst euch die Liste anzeigen. Dann erstellt euch mal einen eigenen Branch:

    git branch
    git branch test-NAME-lalala
    git branch

Jetzt taucht der neue Branch in der Liste auf. Das '+' markiert den aktiven, das sollte im Moment noch master sein. Wechseln wir also mal dahin, ändern was, added, commiten pullen.

    git checkout test-NAME-lalala
    vim README.md
    git add README.md
    git commit -m "branchblabla"
    git push

Beim Push kommt ein Fehler, da der Branch noch nicht auf dem Server existiert, das machen wir einmalig mit

    git push --set-upstream origin test-NAME-lalala

Danach können wir normal pushen. Sobald der Branch auf dem Server ist, kann man es auch auf GitHub betrachten. 
 Man kann jetzt jederzeit zwischen den branches wechseln und sich einfach mal die geänderte Datei ansehen - die ist in jedem Branch anders. 

    git checkout master
    cat README.md
    git checkout test-NAME-lalala
    cat README.md

**NOCHMAL: JEDER SOLLTE IN SEINEM EIGENEN BRANCH ARBEITEN**

Jetzt sollte man natürlich nicht zu lange in seiner eigenen Welt arbeiten, sondern regelmäßig zwischen den Branches mergen.

### merge branch nach master

    git checkout master
    git merge test-NAME-lalala

Wenn es zu keinen Konflikten kommt, dann ist der Master nun identisch mit dem Branch. Also sofort:

    git push

**WICHTIG: Meistens möchte man nur Teile zusammenführen, daher kann man hinter den merge Befehl Pfade schreiben, dann bezieht sich das merge nur auf diese Pfade - ansonsten geht es rekursiv auf den aktuellen Pfad. Das sollte auch die Regel sein, da es bei parallelem Arbeiten sonst nur zu Konflikten kommt. (Die wir handhaben, wie ich das oben beschrieben habe, Stichwort Lernprozess.) Grundsätzlich gilt: Ändert und commited in eurem Branch nur, was auch gebraucht wird und arbeitet kleinschrittig.**

**NOCH WICHTIGER: Das hier ist nur exemplarisch, wir machen das nämlich über Pull Requests!**

### merge master nach branch

Will ich meine Kopie auf den Stand des Masters bringen, wechsel ich dahin und merge:

    git checkout test-NAME-lalala
    git merge origin/master
    git push

### nochmal branches

Das ist absolut essentiell. Übt das. Wir sollten hier im Workshop jetzt mal eben alle zusammen Konflikte bauen und Teilmergen, damit das einigermaßen sitzt.

### help

Man kann sich hiermit die jeweilige Hilfe ausgeben lassen.
`git help` zeigt einem die möglichen Operationen, mit `git help <OPERATION>` bekommt man dann mehr Details.

### pull request

Hat man nun etwas fertig sollte es zeitnah in den Master. Dafür kann man dann in seinem Branch auf Github einen Pull-Request eröffnen. Hierbei kann es natürlich zu Konflikten kommen, die muss man dann über das Webinterface auflösen. Sind sie dann oder vorher schon Konfliktfrei, kann man den Merge direkt in Github machen.

**Grundsätzlich gilt: Ändert und commited in eurem Branch nur, was auch gebraucht wird und arbeitet kleinschrittig. Keiner will einen Merge mit 433 Konflikten - da wirft man viel Arbeit weg oder macht sie sich beim mergen.**


**Wichtig: Achtet immer darauf, dass ihr unseren Fork als Base auswählt. Ein Rebase (also unseren Fork als Standard setzen), ist nach meinem Kenntnisstand nicht möglich.

## Abschluss

**Absolut wichtig:**
* Eigene branches
* Immer zuerst pull und git merge origin/master in seinem branch, bevor man was macht
* Zeitnah commiten und pushen
* Konflikte besprechen
* Merge in Master nur nach Pull-Request
* Pushen nicht vergessen

Wir können hier nicht alles in der Breit machen, das bräuchte einen ganzen Tag. Oben ist das wichtigste Handwerkszeug. Setzt euch einfach mal hin uns spielt in einem einfachen Repo damit. 

**Bitte, nein, kein Bitte. Räumt eure Repos wieder weg:**
* Repo auswählen
* Settings
* Ganz unten in der Danger Zone 'Delete Repository'