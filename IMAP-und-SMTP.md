# IMAP und SMTP
Dieser Artikel bezieht sich auf den Fall, in dem der Nutzer uns die Daten zu seinem E-Mailpostfach übergeben hat, also E-Mailadresse und -passwort. 

In diesem Fall wird zuerst versucht die Serveradressen für IMAP- und SMTP-Server des Providers des Nutzers zu ermitteln. Dies geschieht über eine Anfrage an die [Thunderbird ISP-Datenbank](https://support.mozilla.org/en-US/kb/isp-database). Dabei muss der Annoying34 ausführende Server Ciphersuites unterstützen, die über die Standardunterstützung in Java hinausgehen, siehe dazu [Probleme mit Java Standardkryptographie](https://github.com/Annoying34/Annoying34-Backend/wiki/Probleme-mit-Java-Standardkryptographie). Im Folgenden wird angenommen, dass die korrekten Serveradressen vorliegen und die eingegebenen Nutzerdaten korrekt sind.

## IMAP
Um eine Liste der Kommunikationspartner zu erhalten wird das Postfach des Nutzers mit Hilfe des [IMAP-Protokolls](https://tools.ietf.org/html/rfc3501) durchsucht. Dabei werden sukkzessiv alle Order geöffnet und die Envelopes aller Nachrichten je Ordner gesammelt geFETCHt. Die Funktionalität dafür liefert [Java Mail](https://javaee.github.io/javamail/)(lizensiert wahlweise mit GPLv2 oder CDDL). Die Envelopes werden dann nach den Senderadressen durchsucht und diese als Set gespeichert. Wahlweise kann ein Set der E-Mailadresse oder ein Set der Domains zurückgegeben werden.

    public class ImapQuery extends MailAccessor {

      public ImapQuery(String address, String password, 
          String imapServer) {
        ...
      }

      public Set&lt;String&gt; getSenderDomains() {
        ...
      }

      public Set&lt;MailAddress&gt; getSenderMailAddresses() {
        ...
      }
    }

## SMTP
Über das [SMTP-Protokoll](https://www.ietf.org/rfc/rfc2821.txt) werden die Anfragen an die Unternehmen geschickt. Dabei verbindet sich Annoying34 auf den SMTP-Server des Mailproviders und versendet eine Mail mit der Anfrage an den Nutzer und setzt dabei eine beliebige Liste von Unternehmen und den BCC. 