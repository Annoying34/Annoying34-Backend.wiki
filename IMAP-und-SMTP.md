# IMAP und SMTP
Dieser Artikel bezieht sich auf den Fall, in dem der Nutzer uns die Daten zu seinem E-Mailpostfach übergeben hat, also E-Mailadresse und -passwort. 

In diesem Fall wird zuerst versucht die Serveradressen für IMAP- und SMTP-Server des Providers des Nutzers zu ermitteln. Dies geschieht über eine Anfrage an die Thunderbird ISP-Datenbank (siehe https://support.mozilla.org/en-US/kb/isp-database). Dabei muss der Annoying34 ausführende Server Ciphersuites unterstützen, die über die Standardunterstützung in Java hinausgehen, siehe dazu [Probleme](https://github.com/Annoying34/Annoying34-Backend/wiki/Probleme-mit-Java-Standardkryptographie)
## IMAP
