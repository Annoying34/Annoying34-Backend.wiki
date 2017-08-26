# IMAP und SMTP
Dieser Artikel bezieht sich auf den Fall, in dem der Nutzer uns die Daten zu seinem E-Mail-Postfach übergeben hat, also E-Mail-Adresse und -passwort. 

In diesem Fall wird zuerst versucht die Serveradressen für IMAP- und SMTP-Server des Providers des Nutzers zu ermitteln. Dies geschieht über eine Anfrage an die [Thunderbird ISP-Datenbank](https://support.mozilla.org/en-US/kb/isp-database). Dabei muss der Annoying34 ausführende Server Ciphersuites unterstützen, die über die Standardunterstützung in Java hinausgehen, siehe dazu [Probleme mit Java Standardkryptographie](https://github.com/Annoying34/Annoying34-Backend/wiki/Probleme-mit-Java-Standardkryptographie). Im Folgenden wird angenommen, dass die korrekten Serveradressen vorliegen und die eingegebenen Nutzerdaten korrekt sind.

## IMAP
Um eine Liste der Kommunikationspartner zu erhalten wird das Postfach des Nutzers mit Hilfe des [IMAP-Protokolls](https://tools.ietf.org/html/rfc3501) durchsucht. Dabei werden sukkzessiv alle Ordner geöffnet und die Envelopes aller Nachrichten je Ordner gesammelt geFETCHt. Die Funktionalität dafür liefert [Java Mail](https://javaee.github.io/javamail/) (lizensiert wahlweise mit [GPLv2](https://www.gnu.org/licenses/old-licenses/gpl-2.0.en.html) oder [CDDL](https://opensource.org/licenses/cddl1.php)). Die Envelopes werden dann nach den Senderadressen durchsucht und diese als Set gespeichert. Wahlweise kann ein Set der E-Mail-Adressen oder ein Set der Domains zurückgegeben werden.

    public class ImapQuery extends MailAccessor {

      public ImapQuery(String address, String password, 
          String imapServer) {
        ...
      }

      public Set<String> getSenderDomains() {
        ...
      }

      public Set<MailAddress> getSenderMailAddresses() {
        ...
      }
    }

## SMTP
Über das [SMTP-Protokoll](https://www.ietf.org/rfc/rfc2821.txt) werden die Anfragen an die Unternehmen geschickt. Dabei verbindet sich Annoying34 auf den SMTP-Server des Mailproviders und versendet eine Mail mit der Anfrage an den Nutzer und setzt dabei eine beliebige Liste von Unternehmen und den BCC.

    public class SmtpSender extends MailAccessor {

      public SmtpSender(String address, String password,
          String smtpServer) {
        ...
      }

      public void sendMail(List<String> recipients,
          String subject, String content) {
        ...
      }
    }

### Anfrageinhalt
Der Inhalt der Anfrage nach den Daten gemäß BDSG §34 geschieht über ein Template in das Name des Senders und das Datum der gesetzten Frist eingefügt werden. Der Anfragetext lautet wie folgt (fettgedruckte Ausdrücke werden ersetzt):

> Sehr geehrte Damen und Herren,<br/><br/>
> auf der Grundlage von § 34 Bundesdatenschutzgesetz (BDSG) bitte ich unentgeltlich um folgende Auskunft:<br/>
> Alle die über mich gespeicherten personenbezogenen Daten, deren Herkunft und den Zweck der Speicherung. Sollten die zu meiner Person gespeicherten Daten an Dritte übermittelt worden sein, bitte ich um Auskunft über die Empfänger mit Name und letztbekanner Anschrift.<br/><br/>
> Bitte senden Sie mir die Daten an meine letzte Ihnen bekannte postalische Adresse. Ich setze Ihnen zur Erfüllung meiner Forderungen eine Frist bis zum **Wochentag Datum in zwei Wochen**. Sollten Sie dieses Schreiben ignorieren, werde ich mich an den zuständigen Landesdatenschutzbeauftragten wenden. Außerdem behalte ich mir weitere rechtliche Schritte vor.<br/><br/>
> Mit freundlichen Grüßen<br/>
> **Name**
