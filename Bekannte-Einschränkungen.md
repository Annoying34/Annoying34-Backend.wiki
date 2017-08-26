# Bekannte Einschränkungen #

## E-Mail-Infrastruktur
* Wenn der Mail-Provider des Nutzers nicht in der [Thunderbird ISP Datenbank](https://support.mozilla.org/en-US/kb/isp-database) vorkommt, gibt es keine einfache Möglichkeit im Interface die IMAP- und SMPT-Serveradressen einzugeben (manuelles Editieren der Requests ist notwendig)
* Bestimmte Fehler, etwa falsche E-Mail/Passwort-Kombination, sind zwar im Backend bekannt, werden aber dem Frontend und damit dem Nutzer nicht zur Verfügung gestellt

## Server
* Der Server muss die [Java Cryptography Extension](http://www.oracle.com/technetwork/java/javase/downloads/jce8-download-2133166.html) ausführen dürfen

## Crawler


* Der Crawler benutzt eine Prioritäten-Liste, die Wörter wie "impressum", "info", "datenschutz" etc enthält. Eine Erweiterung dieser Wortliste würde die Qualität bezüglich des Findens der E-Mail-Adressen verbessern.

* `MAX_PAGES_TO_SEARCH` könnte niedrig gewählt werden (beispielsweise unter 20) und die Anzahl der zu suchenden Seiten könnte dann nicht mehr ausreichen, bis man auf der richtigen Seite landet.

* Wenn man wiederrum `MAX_PAGES_TO_SEARCH` zu hoch wählt, könnten Perfomance-Probleme auftreten(der Crawler braucht zu lange, bis er die Seiten durchforstet.)

* Die FavIcon Methode sucht nach Dateiendungen mit .png, .ico, und .svg. Es könnten andere Dateiendungen für FavIcons geben, die wir in unserer FavIcon Methode nicht berücksichtigt haben.

* Eine E-Mail-Adresse wie "xyz**at**datenschutz.de" wird  in unserem regulären Ausdruck nicht berücksichtigt. Es wird nur (at), [at] und @ berücksichtigt. Es wäre hilfreich, wenn man "at" zwischen @ und  Teilstring(Beispiel: atu@info.de o.Ä.)  unterscheiden könnte. 