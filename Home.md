Welcome to the dockerfile_generator wiki!
==== dockerfile_generator ====

Eine Methoden Modul um externe Dockerfiles oder Docker Images zu Modifizieren.

Die Classe heist dockerfile_creater.
<code>
from dockerfile_generator import dockerfile_creater
</code>

^ Variable ^ Beschreibung ^
| .workdir | Das Verzeichnis in den das Python Script arbeitet |
| .dockerfile | Eine Liste von Zeilen die in das Dockerfilescript geschriben werden |
| .copyfiles | Eine Liste von Dateien oder Verzeichnisen die in das .workdir Verzeichnis erstelt worden sind |
| .tag | Der Tag des generirten Docker-Image |
| .gitdir | Das Verzeichnis des geladenen git-Repositorys |
| .httpfile | |
| .healthhttp | die URL die bei einer Selbsttest Anweisung abgefragt wird |
| .registry | Angabe wie man ein privates Docker-Registry kontaktirt |
| .dockerdir | das Verzeichnis in den das Docker-Image generirt wird |
| .dockername | der Name des Dockerfile das generirt wird |

^ Methode ^ Attribute ^ Beschreibung ^
| init | dockerdir, dockername, registry | Bei der Initialisierung des dockerfile_generator kann angegeben werden wo die Dateistrucktur für die generirung zwischengespeichert werden sollen. Welchen Namen das Dockerfile Script haben soll. Und wie das private Registry kontaktirt wird wenn es eines gibt. |
^ Config ^
| .write_config | | Speichert ein Configfile-Beispiel mit den Namen dockerfile_generator_example.cfg. Es können darin Vorgabewerte, Befehle, Befehlsparameter und handhabung von Betriebsystemen definirt werden. |
^ git ^
| .git_clean_m | path | Die Methode geht in das angegebene Verzeichnis und versucht dort ein git-Repository zu aktualisieren |
| .git_get_m | repository | Holt das per URL angegebene git-Repository. Es setzt auch die .gitdir Variable zu den Verzeichnis des heruntergeholten git-Repository |
^ File ^
| .copy_in | pathlist, autoadd | Copiert ducrh pathlist definirte Files und Verzeichnise in das Dockerdir. autoadd ist ein Programminternes Fack das auf eine andere Art die Daten kopiert und in die .copyfile Liste einträgt. |
| .copy_HTTP | url | holt die durch url definirte Datei und überträgt diese in das Dockerdir. |
| .rm_copy_files | debug | Löscht alle in der  Liste .copyfile eingetragenen Files. Das Flack debug schaltet die Methode aus. |
^ Bearbeitung ^
| .line_add | input, file ,nocash | Fügt eine Text-Zeile oder ein Text-File zum Dockerfile-Script hinzu. Das Flack file bestimmt ob eine Text-Zeile oder eine Text-Datei angegeben ist |
| .line_del | text | Löscht Zeilen aus den Dockerfile-Script die das angegebene Suchwort enthalten |
| .line_rewrite | search, text , nocash | Ersetzt alle Zeilen die den angegebenen Suchbegriff enthalten gegen die angegebenen Text-Zeile |
| .add_dockerverzeichnis | pathlist, dir, delexpose, start | Fügt den Dockerfile-script eine Dockerfile Datei hinzu die in angegebenen Verzeichnis liegt. Das Flack dir bestimmt ob auch alle Dateien in angegebenen Verzeichnis in das dockerdir verzeichnis kopiert werden soll. Das Flack delexpose bestimmt ob EXPOSE anweisungen mit eingefügt werden sollen oder nicht. Das Flack start gibt an ob die FROM Anweisung übernommen werden soll oder nicht. |
| .add_betriebsystem_clean | base | Es werden für das angegebenen Betribsystem Update und Upgrade Befehle in das Dockerfile-Script eingefügt |
| .add_uwsgi_product | conf_dir, initfile, cmd, nocash | Einbauen eines UWSGI Produktes. Dabei werden die benötigten Module aus den init File gelesen und den Dockerfile-Script hinzugefügt. Der Image Start Befehl kann geändert werden.|
| .add_healthcheck | command, interval, timeout, httpbase | Fügt den healthceck in das Dockerfile-Script ein. command gibt das Kommando an das ausgeführt wird oder die URL die abgefragt wird. interval und timeout geben Zeiteinstellungen für den Test vor in Sekunden. httpbase stellt das Betriebssystem ein mit den die angegebene URL getestet wird. Wenn httpbase nicht angegeben ist wird der command Befhel direkt ausgeführt. |
| Das Attribut nocash gibt die Möglichkeit das Cashing System von Docker an der angegebenen Stelle durch einen kleinen Trick zu umgehen. |||
^ Erstellen ^
| .start_dockerfile | image, fromreg | Es wird der start das Dockerfile-script in die Liste Dockerfile geschrieben. image legt fest auf welches Docker-Image das Dockerfile aufbaut. Das Flack fromreg bestimmt ob das Docker Image von eingestellten privaten Registry kommt oder direckt von DockerHub |
| .write_dockerfile | nogpg | Es wird das Dockerfile in das von Dockerdir vorgegebene Verzeichnis generirt. Das Flack nogpg versucht gpg Checks die in Dockerfile stehen herauszufiltern. |
| .build_image | tag, <del>buildoption, errordirclean</del> | Hier wird das Docker-Image mit den angegebenen Tag erzeugt. Ein existirendes Docker-Image mit diesen Tag wird dabei auf den Tag old umbenannt |
| .test_image | cmd, waittime, noservice, toreg, httpbase | Es wird das generirte Docker-Image gestartet und getestet. cmd ist das command oder die URL mit der das Image getestet wird. waittime bestimmt wie viele Sekunden nach den Starten des Containers gewartet wird bis der Test Befehl ausgefürt wird. Das Flack noservice gibt an ob das Image einen Deamon-Service enthält oder nicht. das Flack toreg bestimmt ob das Image nach erfolgreichen Test in das private Registry übertragen werden soll oder nicht. httpbase gibt an auf welchen Betriebsystem eine angegebene URL überprüft wird. Wird httpbase nicht angegeben wird cmd als ausfürbares Commando angesehn. |
^ Registry ^
| .to_registry | reg, push | Es wird das vorherige, auf Tag old umgeschribene, Image und das erstelte image in das private Registry übertragen. reg gibt an wie ein privates Docker-Registry kontactirt wird. Mit den Flack push ist ein internes Flack das extern keinen Sinn hat da es die Methode umwirksam macht. |
| .retag_and_push | oldTag, newTag, push | Hiermit kann man den Tag eines Image von oldTag zu newTag umschreiben. Das Flack push bestimmt ob diese änderung auch in ein privates Registry übertragen werden soll. |
^ Sub Methoden ^
| .existst_tag | tag, stag, testID | Überprüft ob ein Tag existirt, sowohl algemein als auch speziell bei einen Docker Repository. tag ist der Such-Tag für die allgemeine Suche. stag ist der Such-Tag der in Docker Repository mit der Hash-ID testID gesucht wird. Die Rückgabe ist ein Flack |
| .image_fail | | Schreibt bei einen Fehler in der Methode .test_image das getestete Image auf den Tag false um und schreibt das vorherige Image von old wider auf den vorgegebenen Tag zurück. |
| .http_command | httpbase, cmd | Sucht in der Config ob das in httpbase angegebenen Betriebsystem definirt ist und , falls vorhanden, fügt die Betriebsystem typische Web abfrage Kommando den in cmd angegebenen URL hinzu und gibt das zurück. Sollte das angegebenen Betriebsystem nicht gefunden werden geht man davon aus das cmd ein ausfürbares Commando ist und gibt das unverändert zurück. |
| .path2file | pathlist | Macht aus einer angegebenen Liste von Path Elementen einen Betriebsystem abhängigen Path-String und gibt diesen zurück | 
| .tag_to_rep | tag | Nimmt den angegebenen Tag und gibt das Repository zurück |
| .rawmodul_to_modul | rawmodul | extrahiert aus einen rohen pip Modul String (Ausgabe von Configparser aus UWSGI-init-Dateien) den Modul string | 