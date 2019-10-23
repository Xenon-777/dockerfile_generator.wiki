<div class="level3">

<p>
Eine Methoden Modul um externe Dockerfiles oder Docker Images zu Modifizieren.
</p>

<p>
Die Classe heist dockerfile_creater.
</p>
<pre class="code">from dockerfile_generator import dockerfile_creater</pre>
<div class="table sectionedit2"><table class="inline">
	<thead>
	<tr class="row0">
		<th class="col0"> Variable </th><th class="col1"> Beschreibung </th>
	</tr>
	</thead>
	<tr class="row1">
		<td class="col0"> .workdir </td><td class="col1"> Das Verzeichnis in den das Python Script arbeitet </td>
	</tr>
	<tr class="row2">
		<td class="col0"> .dockerfile </td><td class="col1"> Eine Liste von Zeilen die in das Dockerfilescript geschriben werden </td>
	</tr>
	<tr class="row3">
		<td class="col0"> .copyfiles </td><td class="col1"> Eine Liste von Dateien oder Verzeichnisen die in das .workdir Verzeichnis erstelt worden sind </td>
	</tr>
	<tr class="row4">
		<td class="col0"> .tag </td><td class="col1"> Der Tag des generirten Docker-Image </td>
	</tr>
	<tr class="row5">
		<td class="col0"> .gitdir </td><td class="col1"> Das Verzeichnis des geladenen git-Repositorys </td>
	</tr>
	<tr class="row6">
		<td class="col0"> .httpfile </td><td class="col1"> </td>
	</tr>
	<tr class="row7">
		<td class="col0"> .healthhttp </td><td class="col1"> die <abbr title="Uniform Resource Locator">URL</abbr> die bei einer Selbsttest Anweisung abgefragt wird </td>
	</tr>
	<tr class="row8">
		<td class="col0"> .registry </td><td class="col1"> Angabe wie man ein privates Docker-Registry kontaktirt </td>
	</tr>
	<tr class="row9">
		<td class="col0"> .dockerdir </td><td class="col1"> das Verzeichnis in den das Docker-Image generirt wird </td>
	</tr>
	<tr class="row10">
		<td class="col0"> .dockername </td><td class="col1"> der Name des Dockerfile das generirt wird </td>
	</tr>
</table></div>
<div class="table sectionedit3"><table class="inline">
	<thead>
	<tr class="row0">
		<th class="col0"> Methode </th><th class="col1"> Attribute </th><th class="col2"> Beschreibung </th>
	</tr>
	</thead>
	<tr class="row1">
		<td class="col0"> init </td><td class="col1"> dockerdir, dockername, registry </td><td class="col2"> Bei der Initialisierung des dockerfile_generator kann angegeben werden wo die Dateistrucktur für die generirung zwischengespeichert werden sollen. Welchen Namen das Dockerfile Script haben soll. Und wie das private Registry kontaktirt wird wenn es eines gibt. </td>
	</tr>
	<tr class="row2">
		<th class="col0"> Config </th><td class="col1"></td><td class="col2"></td>
	</tr>
	<tr class="row3">
		<td class="col0"> .write_config </td><td class="col1"> </td><td class="col2"> Speichert ein Configfile-Beispiel mit den Namen dockerfile_generator_example.cfg. Es können darin Vorgabewerte, Befehle, Befehlsparameter und handhabung von Betriebsystemen definirt werden. </td>
	</tr>
	<tr class="row4">
		<th class="col0"> git </th><td class="col1"></td><td class="col2"></td>
	</tr>
	<tr class="row5">
		<td class="col0"> .git_clean_m </td><td class="col1"> path </td><td class="col2"> Die Methode geht in das angegebene Verzeichnis und versucht dort ein git-Repository zu aktualisieren </td>
	</tr>
	<tr class="row6">
		<td class="col0"> .git_get_m </td><td class="col1"> repository </td><td class="col2"> Holt das per <abbr title="Uniform Resource Locator">URL</abbr> angegebene git-Repository. Es setzt auch die .gitdir Variable zu den Verzeichnis des heruntergeholten git-Repository </td>
	</tr>
	<tr class="row7">
		<th class="col0"> File </th><td class="col1"></td><td class="col2"></td>
	</tr>
	<tr class="row8">
		<td class="col0"> .copy_in </td><td class="col1"> pathlist, autoadd </td><td class="col2"> Copiert ducrh pathlist definirte Files und Verzeichnise in das Dockerdir. autoadd ist ein Programminternes Fack das auf eine andere Art die Daten kopiert und in die .copyfile Liste einträgt. </td>
	</tr>
	<tr class="row9">
		<td class="col0"> .copy_HTTP </td><td class="col1"> url </td><td class="col2"> holt die durch url definirte Datei und überträgt diese in das Dockerdir. </td>
	</tr>
	<tr class="row10">
		<td class="col0"> .rm_copy_files </td><td class="col1"> debug </td><td class="col2"> Löscht alle in der  Liste .copyfile eingetragenen Files. Das Flack debug schaltet die Methode aus. </td>
	</tr>
	<tr class="row11">
		<th class="col0"> Bearbeitung </th><td class="col1"></td><td class="col2"></td>
	</tr>
	<tr class="row12">
		<td class="col0"> .line_add </td><td class="col1"> input, file ,nocash </td><td class="col2"> Fügt eine Text-Zeile oder ein Text-File zum Dockerfile-Script hinzu. Das Flack file bestimmt ob eine Text-Zeile oder eine Text-Datei angegeben ist </td>
	</tr>
	<tr class="row13">
		<td class="col0"> .line_del </td><td class="col1"> text </td><td class="col2"> Löscht Zeilen aus den Dockerfile-Script die das angegebene Suchwort enthalten </td>
	</tr>
	<tr class="row14">
		<td class="col0"> .line_rewrite </td><td class="col1"> search, text , nocash </td><td class="col2"> Ersetzt alle Zeilen die den angegebenen Suchbegriff enthalten gegen die angegebenen Text-Zeile </td>
	</tr>
	<tr class="row15">
		<td class="col0"> .add_dockerverzeichnis </td><td class="col1"> pathlist, dir, delexpose, start </td><td class="col2"> Fügt den Dockerfile-script eine Dockerfile Datei hinzu die in angegebenen Verzeichnis liegt. Das Flack dir bestimmt ob auch alle Dateien in angegebenen Verzeichnis in das dockerdir verzeichnis kopiert werden soll. Das Flack delexpose bestimmt ob EXPOSE anweisungen mit eingefügt werden sollen oder nicht. Das Flack start gibt an ob die FROM Anweisung übernommen werden soll oder nicht. </td>
	</tr>
	<tr class="row16">
		<td class="col0"> .add_betriebsystem_clean </td><td class="col1"> base </td><td class="col2"> Es werden für das angegebenen Betribsystem Update und Upgrade Befehle in das Dockerfile-Script eingefügt </td>
	</tr>
	<tr class="row17">
		<td class="col0"> .add_uwsgi_product </td><td class="col1"> conf_dir, initfile, cmd, nocash </td><td class="col2"> Einbauen eines UWSGI Produktes. Dabei werden die benötigten Module aus den init File gelesen und den Dockerfile-Script hinzugefügt. Der Image Start Befehl kann geändert werden.</td>
	</tr>
	<tr class="row18">
		<td class="col0"> .add_healthcheck </td><td class="col1"> command, interval, timeout, httpbase </td><td class="col2"> Fügt den healthceck in das Dockerfile-Script ein. command gibt das Kommando an das ausgeführt wird oder die <abbr title="Uniform Resource Locator">URL</abbr> die abgefragt wird. interval und timeout geben Zeiteinstellungen für den Test vor in Sekunden. httpbase stellt das Betriebssystem ein mit den die angegebene <abbr title="Uniform Resource Locator">URL</abbr> getestet wird. Wenn httpbase nicht angegeben ist wird der command Befhel direkt ausgeführt. </td>
	</tr>
	<tr class="row19">
		<td class="col0" colspan="3"> Das Attribut nocash gibt die Möglichkeit das Cashing System von Docker an der angegebenen Stelle durch einen kleinen Trick zu umgehen. </td>
	</tr>
	<tr class="row20">
		<th class="col0"> Erstellen </th><td class="col1"></td><td class="col2"></td>
	</tr>
	<tr class="row21">
		<td class="col0"> .start_dockerfile </td><td class="col1"> image, fromreg </td><td class="col2"> Es wird der start das Dockerfile-script in die Liste Dockerfile geschrieben. image legt fest auf welches Docker-Image das Dockerfile aufbaut. Das Flack fromreg bestimmt ob das Docker Image von eingestellten privaten Registry kommt oder direckt von <a href="/wiki/doku.php?id=dockerhub" class="wikilink2" title="dockerhub" rel="nofollow">DockerHub</a> </td>
	</tr>
	<tr class="row22">
		<td class="col0"> .write_dockerfile </td><td class="col1"> nogpg </td><td class="col2"> Es wird das Dockerfile in das von Dockerdir vorgegebene Verzeichnis generirt. Das Flack nogpg versucht gpg Checks die in Dockerfile stehen herauszufiltern. </td>
	</tr>
	<tr class="row23">
		<td class="col0"> .build_image </td><td class="col1"> tag, <del>buildoption, errordirclean</del> </td><td class="col2"> Hier wird das Docker-Image mit den angegebenen Tag erzeugt. Ein existirendes Docker-Image mit diesen Tag wird dabei auf den Tag old umbenannt </td>
	</tr>
	<tr class="row24">
		<td class="col0"> .test_image </td><td class="col1"> cmd, waittime, noservice, toreg, httpbase </td><td class="col2"> Es wird das generirte Docker-Image gestartet und getestet. cmd ist das command oder die <abbr title="Uniform Resource Locator">URL</abbr> mit der das Image getestet wird. waittime bestimmt wie viele Sekunden nach den Starten des Containers gewartet wird bis der Test Befehl ausgefürt wird. Das Flack noservice gibt an ob das Image einen Deamon-Service enthält oder nicht. das Flack toreg bestimmt ob das Image nach erfolgreichen Test in das private Registry übertragen werden soll oder nicht. httpbase gibt an auf welchen Betriebsystem eine angegebene <abbr title="Uniform Resource Locator">URL</abbr> überprüft wird. Wird httpbase nicht angegeben wird cmd als ausfürbares Commando angesehn. </td>
	</tr>
	<tr class="row25">
		<th class="col0"> Registry </th><td class="col1"></td><td class="col2"></td>
	</tr>
	<tr class="row26">
		<td class="col0"> .to_registry </td><td class="col1"> reg, push </td><td class="col2"> Es wird das vorherige, auf Tag old umgeschribene, Image und das erstelte image in das private Registry übertragen. reg gibt an wie ein privates Docker-Registry kontactirt wird. Mit den Flack push ist ein internes Flack das extern keinen Sinn hat da es die Methode umwirksam macht. </td>
	</tr>
	<tr class="row27">
		<td class="col0"> .retag_and_push </td><td class="col1"> oldTag, newTag, push </td><td class="col2"> Hiermit kann man den Tag eines Image von oldTag zu newTag umschreiben. Das Flack push bestimmt ob diese änderung auch in ein privates Registry übertragen werden soll. </td>
	</tr>
	<tr class="row28">
		<th class="col0"> Sub Methoden </th><td class="col1"></td><td class="col2"></td>
	</tr>
	<tr class="row29">
		<td class="col0"> .existst_tag </td><td class="col1"> tag, stag, testID </td><td class="col2"> Überprüft ob ein Tag existirt, sowohl algemein als auch speziell bei einen Docker Repository. tag ist der Such-Tag für die allgemeine Suche. stag ist der Such-Tag der in Docker Repository mit der Hash-ID testID gesucht wird. Die Rückgabe ist ein Flack </td>
	</tr>
	<tr class="row30">
		<td class="col0"> .image_fail </td><td class="col1"> </td><td class="col2"> Schreibt bei einen Fehler in der Methode .test_image das getestete Image auf den Tag false um und schreibt das vorherige Image von old wider auf den vorgegebenen Tag zurück. </td>
	</tr>
	<tr class="row31">
		<td class="col0"> .http_command </td><td class="col1"> httpbase, cmd </td><td class="col2"> Sucht in der Config ob das in httpbase angegebenen Betriebsystem definirt ist und , falls vorhanden, fügt die Betriebsystem typische Web abfrage Kommando den in cmd angegebenen <abbr title="Uniform Resource Locator">URL</abbr> hinzu und gibt das zurück. Sollte das angegebenen Betriebsystem nicht gefunden werden geht man davon aus das cmd ein ausfürbares Commando ist und gibt das unverändert zurück. </td>
	</tr>
	<tr class="row32">
		<td class="col0"> .path2file </td><td class="col1"> pathlist </td><td class="col2"> Macht aus einer angegebenen Liste von Path Elementen einen Betriebsystem abhängigen Path-String und gibt diesen zurück </td>
	</tr>
	<tr class="row33">
		<td class="col0"> .tag_to_rep </td><td class="col1"> tag </td><td class="col2"> Nimmt den angegebenen Tag und gibt das Repository zurück </td>
	</tr>
	<tr class="row34">
		<td class="col0"> .rawmodul_to_modul </td><td class="col1"> rawmodul </td><td class="col2"> extrahiert aus einen rohen pip Modul String (Ausgabe von Configparser aus UWSGI-init-Dateien) den Modul string </td>
	</tr>
</table></div>

</div>
Man kann einen -p Parameter an ein Build Python Script übergeben damit neben den Latest Tag auch der Production Tag erstellt wird.