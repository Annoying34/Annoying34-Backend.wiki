Dokumentation von Cem Köylü für das Modul Softwareprojekt Usable Security für Smartphones SS17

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
***

### Vorbereitungen für das Crawlen:

Wir benutzen zwei Listen. Die eine Liste speichert die noch zu besuchenden Seiten(pagesToVisit) und die andere Liste speichert die Seiten, die bereits besucht wurden(pagesVisited).

Mit dem int Wert MAX_PAGES_TO_SEARCH legen wir fest, wie viele Seiten besucht werden dürfen. 

` private static final int MAX_PAGES_TO_SEARCH = 50; `

Am Anfang wird die als Parameter übergebene URL in die pagesToVisit Liste  hinzugefügt.

` pagesToVisit.add(url); `


In einem try-catch benutzen wir eine while-Schleife, in der wir solange bleiben, wie die Liste der bereits besuchten Seiten kleiner ist als die MAX_PAGES_TO_SEARCH und solange wie highPrioEmail == null ist. 

``` 
while (pagesVisited.size() < MAX_PAGES_TO_SEARCH && highPrioEmail == null) {
                String currentUrl;
                SpiderLeg leg = new SpiderLeg(); //  Instanz von SpiderLeg anlegen
                if (pagesToVisit.isEmpty()) 
                {
                    break;
                } 
                else {
                    currentUrl = getNextUrl();
                    pagesVisited.add(currentUrl);
                }
                if (currentUrl == null) {
                    break;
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

Wir ersetzen mit `  list.add(mail.replace("(at)", "@").replace("[at]", "@")); ` alle Vorkommen von (at) oder [at] durch @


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
List<String> mails = new ArrayList<>(leg.getEmails()); // nehme die Mails aus SpiderLeg und füge sie in neu erstellte Liste hinzu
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
private static final String[] prioList = {"presse", "service", "info", "kontakt", "feedback", "mail", "hilfe", "impressum", "datenschutz"};

```


Zu guter Letzt das FavIcon:

```
 public String relativeFavIcon() {
        try {
            Element element = htmlDocument.head()
                .select("link[href~=.*\\.(ico|png|svg)").first();
            return element.attr("abs:href");

        } catch (Exception e) {
            return null;
        }
    }
```
Wir durchsuchen den Header der Seite nach .ico, .png oder .svg Datei-Endungen ab und nehmen das erste, das wir finden.
` htmlDocument.select.head.first()` liefert uns nur die relative URL des FavIcons, deshalb returnen wir mit
` "abs:href" ` die absolute URL, sodass  diese direkt das FavIcon anzeigt. 




