# Bekannte Einschränkungen #

## E-Mail-Infrastruktur
* Wenn der Mail-Provider des Nutzers nicht in der [Thunderbird ISP Datenbank](https://support.mozilla.org/en-US/kb/isp-database) vorkommt, gibt es keine einfache Möglichkeit im Interface die IMAP- und SMPT-Serveradressen einzugeben (manuelles Editieren der Requests ist notwendig)
* Bestimmte Fehler, etwa falsche E-Mail/Passwort-Kombination, sind zwar im Backend bekannt, werden aber dem Frontend und damit dem Nutzer nicht zur Verfügung gestellt

## Server
* Der Server muss die [Java Cryptography Extension](http://www.oracle.com/technetwork/java/javase/downloads/jce8-download-2133166.html) ausführen dürfen

## Crawler

* Crawler uses a priolist that has to be improved in order to find more valuable mails (adding more words to extend the priolist)
* `MAX_PAGES_TO_SEARCH` could be set to a less value that doesn't deliver the mail adress 
* A higher `MAX_PAGES_TO_SEARCH` value could cause perfomance problems (takes too much time to crawl)
* FavIcon method searches for .png, .ico and .svg files, there could be any other file formats which are not considered in our FavIcon method
* An email like "xyzatabc.de" is not considered in our regular expression (only (at), [at] and @)
Need to differentiate "at" in a string