# Annoying 34

Dokumentation für das Modul Softwareprojekt Usable Security für Smartphones SS17

# Inhaltsverzeichnis

1. [Server Struktur](https://github.com/Annoying34/Annoying34-Backend/wiki/Installation-Guide)
2. [Crawler](https://github.com/Annoying34/Annoying34-Backend/wiki/Crawler-Usage)
3. [API Endpunkte](https://github.com/Annoying34/Annoying34-Backend/wiki/API-Endpunkte)
4. [IMAP und SMTP](https://github.com/Annoying34/Annoying34-Backend/wiki/IMAP-und-SMTP)
5. [Probleme mit Java Standardkryptographie](https://github.com/Annoying34/Annoying34-Backend/wiki/Probleme-mit-Java-Standardkryptographie) 
6. [Bekannte Einschränkungen](https://github.com/Annoying34/Annoying34-Backend/wiki/Bekante-Einschr%C3%A4nkungen)

# 1. Server Struktur

Für die Verwendung empfehlen wir die installation der Docker Engine, mindestens in der Version `17.06`.

### Minimale Voraussetzung (getestet):

```
512MB RAM
1 CPU
20 GB SSD
```

#### MySQL

Damit das Backend die erfassten Daten speichern kann ist eine Datenbank notwendig. Damit kein weiteres Setup auf dem Server notwendig ist, wird die mysql Datenbank ebenfalls in einem Docker Container gestartet. Offensichtlicher Nachteil dabei wäre, dass die alle gespeicherten Daten bei jedem Neustart gelöscht worden wären. Um dem vorzubeugen, kann man einen Pfad dem Container Übergeben. In diesem werden dann alle relevanten Daten gespeichert, sodass bei jedem Neustart oder Update des Containers alle bis dahin gespeicherten Daten wieder verfügbar sind.

```
$ mkdir -p /storage/docker/mysql-datadir
$ docker run -d --name=annoying34-mysql --env="MYSQL_ROOT_PASSWORD=FuerNervigeMailsBrauchtManEineDatenbank" -p 3306:3306 --volume=/storage/docker/mysql-datadir:/var/lib/mysql mysql
```

#### Front- und Backend

Front und Backend sind voneinander getrennt und könnten prinzipiell auch auf verschiedenen Maschinen laufen. Da das Frontend eher als Client auf das Backend zugreift. Auch hier werden der einfachheit halber das Front- und Backend als Container auf dem Server gestartet.

Für das Backend ist es wichtig, dass dieses auf die vorher erstellte Datenbank zugreifen kann, daher wird diese einfach in den Container "gelinkt". Ab diesem Moment ist die Datenbank unter der Adresse `mysql` verfügbar.

```
$ docker run -d -p 80:3000 annoying34/annoying34-frontend
$ docker run -d -p 8080:8080 --link annoying34-mysql:mysql annoying34/annoying34-backend
```

## Continuous Integration

Um die Software auf dem Server bei Updates aktuell zu halten, muss eine Reihe von Prozessen definiert werden, welche die Software zusammensetzt.

Der Prozess beginnt damit das ein Entwickler Änderungen im Git Repository pusht. Dadurch wird bei [Dockerhub](https://hub.docker.com/) ein Buildprozess angestoßen, in dem das Image für den Container gebaut wird. Dieses Image steht dann über Dockerhub bereit.

Um das Image nun in einen Container auf dem Server zum laufen zu bringen, kann man alle x Minuten pollen und schauen, ob eine neue Version verfügbar ist. Dafür kann man [Watchtower](https://github.com/v2tec/watchtower) verwenden. Sollte eine neue Version verfügbar sein wird diese dann von dem Watchtower installiert.

# 2. Crawler

**Softwareprojekt A (unbenotet)**
# Crawler 

Funktionen:

1. Nach Eingabe der URL wird die ganze Seite durchsucht
2. Sammeln aller Links auf der Seite
3. Die Domain wird nicht verlassen
4. E-Mail-Adressen werden mithilfe von regulärem Ausdruck gesucht
5. E-Mail-Adressen und Links werden über eine Liste priorisiert
6. FavIcon 

***

### Vorbereitungen für das Crawlen:

Wir benutzen zwei Listen. Die eine Liste speichert die noch zu besuchenden Seiten(pagesToVisit) und die andere Liste speichert die Seiten, die bereits besucht wurden(pagesVisited).

Mit dem int Wert MAX_PAGES_TO_SEARCH legen wir fest, wie viele Seiten besucht werden dürfen. 

`private static final int MAX_PAGES_TO_SEARCH = 50;`

Am Anfang wird die als Parameter übergebene URL in die pagesToVisit Liste  hinzugefügt.

`pagesToVisit.add(url);`


In einem try-catch benutzen wir eine while-Schleife, in der wir solange bleiben, wie die Liste der bereits besuchten Seiten kleiner ist als die MAX_PAGES_TO_SEARCH und solange wie highPrioEmail == null ist. 

``` 
while (pagesVisited.size() < MAX_PAGES_TO_SEARCH && highPrioEmail == null) {
	String currentUrl;
	SpiderLeg leg = new SpiderLeg(); //  Instanz von SpiderLeg anlegen
	if (pagesToVisit.isEmpty()) {
		break;
	} else {
		currentUrl = getNextUrl();
		pagesVisited.add(currentUrl);
	}
	if (currentUrl == null) {
		break;
	}
} 
```


Da wir innerhalb der while-Schleife auch eine Instanz von SpiderLeg (unsere zweite Klasse neben Spider) angelegt haben, ist diese Klasse für das Durchforsten der Seiten verantwortlich. Wir übergeben der ` crawl ` Methode innerhalb der SpiderLeg Klasse als Parameter die URL.
` leg.crawl(currentUrl); `

Dann wird mittels JSOUP eine HTTP Verbindung aufgebaut. Mit einem einfachen HTTP Select werden alle Links auf der Seite gesammelt und in eine Liste gespeichert. Beim Speichern entfernen wir die Anker der Websiten. Das heißt, wir verhindern, dass wir  auf andere Seiten gelangen. Nachdem wir die Websites gespeichert, die Anker entfernt haben, suchen wir die Seiten mithilfe des regulären Ausdruckes (der später erläutert wird), nach E-Mail-Adressen ab. 

``` 
Connection connection = Jsoup.connect(url).userAgent(USER_AGENT).ignoreHttpErrors(true);
Document htmlDocument = connection.get();
this.htmlDocument = htmlDocument;
if (connection.response().statusCode() >= 200 && connection.response().statusCode() < 400) {
	Elements linksOnPage = htmlDocument.select("a[href]");
	for (Element link : linksOnPage) {  // sammle die Links
		links.add(removeAnchorFromLink(link.absUrl("href"))); // entferne dabei Referenzanker
	}
	emails.addAll(searchMailAddressesInPageText(htmlDocument.body().text()));
	return true;
}
return false; 
```


Die Referenzanker entfernen wir mithilfe der Java-internen split Methode:

``` 
private String removeAnchorFromLink(String foundUrl) {
	if (foundUrl.contains("#")) {
		return foundUrl.split("#")[0];
	} else {
		return foundUrl;
	}
} 
```


Mithilfe der `searchMailAdressesInPageText` Methode suchen wir die Seiten mithilfe des regulären Ausdruckes nach E-Mail-Adressen ab.

``` 
public List<String> searchMailAddressesInPageText(String pageText) {
	List<String> list = new ArrayList<>();
	Matcher matcher = VALID_EMAIL_ADDRESS_REGEX.matcher(pageText);
	while (matcher.find()) {
		String mail = matcher.group();
		list.add(mail.replace("(at)", "@").replace("[at]", "@"));
	}

	return list;
} 
```

Wir ersetzen mit `list.add(mail.replace("(at)", "@").replace("[at]", "@"));` alle Vorkommen von `(at)` oder `[at]` durch `@`


Der reguläre Ausdruck als Variable:

```
private static final Pattern VALID_EMAIL_ADDRESS_REGEX = 
Pattern.compile("[A-Z0-9._%+-]+(@|\\(at\\)|\\[at\\])[A-Z0-9.-]+\\.[A-Z]{2,6}", Pattern.CASE_INSENSITIVE); 
```


***
**Erklärung des regulären Ausdrucks**

Teilen den regulären Ausdruck in 4 Teilausdrücke:
1. [A-Z0-9._%+-]
2. (@|\\(at\\)|\\[at\\])
3. [A-Z0-9.-]
4.  \\.[A-Z]{2,6}

* zu 1: Der Teilausdruck sagt uns, dass die E-Mail Adresse mit einem Buchstaben oder mit einer Zahl beginnen muss. Das Plus-Zeichen prüft auf mehrere Vorkommen der Buchstaben/Zahlen. Beispiel: info..... ( 4 Buchstaben )
* zu 2: Dieser Teilausdruck sagt uns, dass die E-Mail Adresse ein (at), [at] oder @ beinhalten muss, andernfalls schlägt der reguläre Ausdruck fehl. 
* zu 3: Der dritte Teilausdruck sagt uns, dass nach dem (at), [at] oder @ wieder Buchstaben oder Zahlen vorkommen müssen. 
* zu 4: Der vierte und letzte Teilausdruck besteht aus zwei Teilen und begint mit einem /.  ,dies bedeutet, dass vor der Top-Level-Domain ein Punkt sein muss (Beispiel info@bvg.) der zweite Teil [A_Z]{2,6} prüft die Domain und erlaubt, dass eine Domain mindestens 2, höchstens 6 lang sein darf. Dieser Ausdruck beinhaltet auch den Fall von Second-Top-Level Domains (Beispiel info@ebay.com.uk). Natürlich muss die Domain **Buchstaben** enthalten. Zahlen sind nicht erlaubt.
***

 

Wenn wir die Klasse `SpiderLeg` verlassen haben (denn wir sind nun fertig mit dem Sammeln der Links), speichern wir alle zu besuchenden Links in die `pagesToVisit` Liste innerhalb der `Spider` Klasse.

```
pagesToVisit.addAll(leg.getLinks());

```

Dann nehmen wir die durch den regulären Ausdruck gefundene Mail-Adressen aus dem `SpiderLeg` und speichern sie in eine Liste namens `mails`.

``` 
// nehme die Mails aus SpiderLeg und füge sie in neu erstellte Liste hinzu
List<String> mails = new ArrayList<>(leg.getEmails()); 
emails.addAll(mails);
Optional<String> prio = mails.stream()
							.filter(Spider::isPrio)
							.filter(mail -> Spider.emailHasSameDomain(url, mail))
							.findAny();
                
if (prio.isPresent()) {
	highPrioEmail = prio.get();
}
```

Wie man sieht, benutzen wir hier Streams und Filter, die es seit Java 8 gibt. Filter sind eine gute Möglichkeit, um passendere Ergebnisse/Resultate zu bekommen. Wir erstellen aus der `mails` Liste einen Stream und wenden auf diesen Filter an. Der Filter besteht darin, dass wir prüfen, ob die gefundenen E-Mail-Adressen dieselbe Domain aufweisen wie die URL, die uns übergeben wurde. Wenn das der Fall ist, weisen wir der Variable `highPrioEmail` diese E-Mail-Adresse zu. 


Die `emailHasSameDomain` Methode sieht so aus:

```
private static boolean emailHasSameDomain(String url, String context) {
	String domainUrl = getDomainName(url);
	return !StringUtils.isEmpty(domainUrl) && !StringUtils.isEmpty(context) && context.contains(domainUrl);
} 
```

Mit der `getDomainName()` Methode finden wir die Domain der URL raus, indem wir den Teil nach "www." ausgeben.

``` 
private static String getDomainName(String url) {
	try {
		URI uri = new URI(url);
		String domain = uri.getHost();
		return domain.startsWith("www.") ? domain.substring(4) : domain;
	} catch (URISyntaxException | NullPointerException e) {
		return "";
	}
} 
```

Des Weiteren haben wir eine Prioritäten-Liste, die einige Strings enthält. Die Methode `isPrio` überprüft, ob die gefundene E-Mail-Adresse den Strings aus unserer Prioritäten-Liste entspricht und gibt dementsprechend true zurück.

Prüfen mit der `isPrio` Methode, ob die E-Mail-Adresse Wörter aus unserer `prioList` Liste enhält

``` 
private static boolean isPrio(String context) {
	for (String keyword : prioList) {
		if (context.toLowerCase().contains(keyword.toLowerCase())) {
			return true;
		}
	}
	return false;
}
```
So sieht unsere Prioritäten-Liste aus:

```
private static final String[] prioList = { "presse", "service", "info", 
										"kontakt", "feedback", "mail", 
										"hilfe", "impressum", "datenschutz"};

```


Zu guter Letzt das FavIcon:

```
public String relativeFavIcon() {
	try {
		Element element = htmlDocument.head().select("link[href~=.*\\.(ico|png|svg)").first();
		return element.attr("abs:href");
	} catch (Exception e) {
		return null;
	}
}

```

Wir durchsuchen den Header der Seite nach .ico, .png oder .svg Datei-Endungen ab und nehmen das erste, das wir finden.
` htmlDocument.select.head.first()` liefert uns nur die relative URL des FavIcons, deshalb returnen wir mit
` "abs:href" ` die absolute URL, sodass  diese direkt das FavIcon anzeigt. 

# 3. API Endpunkte

## `GET` /companies

### Parameterlos 

`localhost:8080/companies`
liefert eine Liste von Company-Objekten zurück. <br>

```javascript
[
    {
        "id": 1,
        "name": "test company",
        "email": "mail@testcompany.com",
        "imageURL": "/faviconurl",
        "domain": "testcompany.com",
        "selected": false
    },
    {
     ...
]
```

### mit Parametern

man kann auch die Email, Passwort und optional die IMAP-URL übergeben(header). Daraufhin wird in der Mailbox nach passenden Firmen gesucht. Matches werden selectiert und unbekannte Firmen werden gecrawlt.
die Parameter sind:
* `email`
* `password`
* `imapURL`  (optional)

## `POST` /companies
Der Companies-Post Request löst die Email und Tokengenierung und den Mailversand aus. Folgende Parameter sind in Header zu übergeben
* `name`
* `email`
* `password`
* `smtpUrl` (optional)


## `PUT` /companies
Es gibt die Möglichkeit, dass der Nutzer über die Schnittstelle selbst Companies anlegen kann. Folgende Parameter sind notwendig:
* `name`
* `email`

Desweiteren muss im HTML-Body die Liste von Companys übergeben werden. Es werden nur Emails gesendet, bei Companies, die selectiert wurden. Im Anschluss wird der User gespeichert und ein Token für den späteren Zugriff generiert.

## `GET` /mail/header
Statischer Rückgabewert: E-Mail Header für die Datenschutzauskunftsmail

## `GET` /mail/body
Statischer Rückgabewert: E-Mail Body(Text) für die Datenschutzauskunftsmail

## `POST` /mail/addresses
Es ist auch möglich, dass der User eine Liste von Mailaddressen sendet, die dann gecrawlt werden können. So muss der User seine Nutzerdaten nicht an uns übertragen.

```javascript
[ "email1@test.com", "email2@test.com",... ]
```

## `GET` /user
Mittels Token kann der User identifiziert werden. Diesen bekommt der User nach dem /companies Post-Request. Als Rückgabewert bekommt der User eine Liste von Firmen, die er angeschrieben hatte.
`localhost:8080/user?token=<insert token here>`


# 4. IMAP und SMTP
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

# 5. Probleme mit Java Standardkryptographie

Um das Crawlen der E-Mails zu ermöglichen, muss das Postfach des Nutzers zugänglich sein. Dafür benötigen wir die Adresse des zum E-Mailkonto gehörenden IMAP-Servers. Den Nutzer nach diesem zu fragen wäre eine für ebenjenen aufwändige und daher abschreckende Variante, diese Daten zu erhalten. Wir haben uns daher dafür entschieden den Mechanismus des Thunderbird-Mailclients zu übernehmen, der zu Mailservern mit großer Nutzerbasis entsprechende Serveradressen in einer ISP-Datenbank (siehe [https://support.mozilla.org/en-US/kb/isp-database](https://support.mozilla.org/en-US/kb/isp-database)) führt, die man dann im XML-Format auf [https://autoconfig.thunderbird.net/v1.1/](https://autoconfig.thunderbird.net/v1.1/) abrufen kann.

Beim Abrufen der Serverkonfigurationen via Java trat dann das Problem auf, dass obengenannte Seite verhältnismäßig hohe Anforderungen an die verwendeten kryptographischen Ciphersuites stellt. Insbesondere reicht die standartmäßig mit Java mitgelieferte Kryptographie nicht aus, um die ISP-Datenbank aufzurufen. 

Die Lösung/der Workaround ist die Java Cryptography Extension ([http://www.oracle.com/technetwork/java/javase/downloads/jce8-download-2133166.html](http://www.oracle.com/technetwork/java/javase/downloads/jce8-download-2133166.html)) auf dem Server zu installieren, auf dem die Funktionalität von Annoying34 ausgeführt werden muss. Diese JCE unterliegen u.a. den US export laws und verbieten uns daher insbesondere das Anbieten des Dienstes an Nutzer aus Ländern, gegen die die USA ein Embargo verhängt haben, sowie an Personen auf beliebigen Denied Party/Person Listen der US-Regierung.

# 6. Bekannte Einschränkungen

## E-Mail-Infrastruktur
* Wenn der Mail-Provider des Nutzers nicht in der [Thunderbird ISP Datenbank](https://support.mozilla.org/en-US/kb/isp-database) vorkommt, gibt es keine einfache Möglichkeit im Interface die IMAP- und SMPT-Serveradressen einzugeben (manuelles Editieren der Requests ist notwendig)
* Bestimmte Fehler, etwa falsche E-Mail/Passwort-Kombination, sind zwar im Backend bekannt, werden aber dem Frontend und damit dem Nutzer nicht zur Verfügung gestellt

## Server
* Der Server muss die [Java Cryptography Extension](http://www.oracle.com/technetwork/java/javase/downloads/jce8-download-2133166.html) ausführen dürfen

## Crawler

* Der Crawler benutzt eine Prioritäten-Liste, die Wörter wie "impressum", "info", "datenschutz" etc enthält. Eine Erweiterung dieser Wortliste würde die Qualität bezüglich des Findens der E-Mail-Adressen verbessern.
* `MAX_PAGES_TO_SEARCH` könnte niedrig gewählt werden (beispielsweise unter 20) und die Anzahl der zu suchenden Seiten könnte dann nicht mehr ausreichen, bis man die richtige Seite findet.
* Wenn man wiederrum `MAX_PAGES_TO_SEARCH` zu hoch wählt, könnten Perfomance-Probleme auftreten(der Crawler braucht zu lange, bis er alle Seiten traversiert hat.)
* Die FavIcon Methode sucht nach Dateiendungen mit .png, .ico, und .svg. Es könnten andere Dateiendungen für FavIcons geben, die wir in unserer FavIcon Methode nicht berücksichtigt haben.
* Eine E-Mail-Adresse wie "xyz**at**datenschutz.de" wird  in unserem regulären Ausdruck nicht berücksichtigt. Es wird nur (at), [at] und @ berücksichtigt. Es wäre hilfreich, wenn man "at" zwischen @ und  Teilstring(Beispiel: atu@info.de o.Ä.)  unterscheiden könnte. 
