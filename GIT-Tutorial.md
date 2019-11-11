# GIT Workshop

**Sorry. this is for internal usage and only available in german.**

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

Zuerst holen wir das Hauptrepo:

    git clone git@github.com:arpg-sophisticated/ar-tu-do.git

Falls ihr es schon auf eurem Rechner habt, dann geht in das Verzeichnis und macht ein Update. Sollte man eigentlich immer als erstes machen, wenn man mit der Arbeit anfängt:

    git pull

Wir kopieren den Schlüssel in das Verzeichnis, dabei sollte NAME passend gewählt werden:

    cd ar-tu-do/ssh
    cp -a ~/.ssh/id_rsa.pub ./NAME.pub

Bitte achtet darauf, dass die Datei die Endung '.pub' hat, sonst nimmt kein Skript die später nicht auf. Nun fügen es wir dem REPO hinzu, machen einen commit und pushen das auf den Server.

    git add NAME.pub
    git commit -m "SSH Schlüssel Workshop, also irgendwas sinnvolles"
    git push

Jetzt ist euer Schlüssel für mich im Repo bereitgestellt.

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

### clone 

Hiermit legt ihr eine lokale Kopie des Repositorys an. Wenn keine weitere Optionen mitgegeben werden, dann wird der Branch 'master' kopiert. Auf Branches gehen wir noch ein. 

### pull

Dieser Befehl synchronisiert eure lokale Kopie mit der Serverversion. Hierbei kann es zu Konflikten kommen auf die wir später noch eingehen.

### add

Hiermit werden Änderungen bzw. Dateien oder Ordner für den nächsten Commit vorgemerkt. Als Parameter kann ein Verzeichnis oder einzelne Dateien angegeben werden. Verzeichnisse werden dann immer rekursiv auf Änderungen überprüft.

### commit

Sofern ihr Änderungen mit add vorgemerkt habt, könnt ihr sie damit in eurer lokalen Kopie committen.

    git commit

Zeigt euch, sofern ihr etwas mit add vorgemerkt habt, eine entsprechende Liste an mit Änderungen die dabei sind, aber auch Dateien, die nicht im commit enthalten sind. Wichtig: Immer eine sinnvolle Message ganz oben hinterlegen (mehr dazu später).

### push

Damit übertragt ihr die Änderungen final auf den Server, oder genauer, die Remote Kopie eures Branches. Im obigen Beispiel machen wir das direkt mit dem Master. Das war dann auch das einzige mal, bei dem wir direkt auf Master pushen. 

Das sind die ganz einfachen Basics. Wir spielen jetzt jeder ein wenig in einem eigenen Repo, wir wollen ja nichts kaputt machen.

## Repository anlegen

Wir werden alle im Rahmen des Workshops ein eigenes kleines Respository anlegen, damit wir uns vorerst nicht in die Quere kommen:
- In GitHub unsere Organisation auswählen und rechts oben 'NEW' auswählen
- Als Namen wählen wir etwas in der Art workshop-NAME (für das Tutorial verwende ich 'marge'). Initialisiert es einfach mit einem README.

## Abschluss

**Bitte, nein, kein Bitte. Räumt eure Repos wieder weg:**
* Repo auswählen
* Settings
* Ganz unten in der Danger Zone 'Delete Repository'