## Crawler Funktion
### Gegebene URL durchsuchen und passende E-Mail-Adressen speichern
Wir benutzen zwei Listen. Die eine Liste speichert die noch zu besuchenden Seiten(pagesToVisit) und die andere Liste speichert die Seiten, die bereits besucht wurden(pagesVisited).

### Vorbereitungen für das Crawlen:
Mit dem int Wert MAX_PAGES_TO_SEARCH legen wir fest, wie viele Seiten besucht werden dürfen. 
`private static final int MAX_PAGES_TO_SEARCH = 50; `

Am Anfang wird die als Parameter übergeben URL in die pagesToVisit Liste  hinzugefügt.
`pagesToVisit.add(url);`

In einem try-catch benutzen wir eine while-Schleife, in der wir solange bleiben, wie die Liste der bereits besuchten Seiten kleiner ist als die MAX_PAGES_TO_SEARCH und solange wie highPrioEmail == null ist. 

```
  while (pagesVisited.size() < MAX_PAGES_TO_SEARCH && highPrioEmail == null) {
                String currentUrl;
                SpiderLeg leg = new SpiderLeg();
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










```private static final String[] prioList = {"presse", "service", "info", "kontakt", "feedback", "mail", "hilfe", "impressum", "datenschutz"};```

Prüfen mit der `isPrio` Methode, ob die E-Mail-Adresse Wörter aus unserer `prioList` Liste enhält
` private static boolean isPrio(String context) {
        for (String keyword : prioList) {
            if (context.toLowerCase().contains(keyword.toLowerCase())) {
                return true;
            }
        }
        return false;
    }`


Wir prüfen außerdem, ob die gefundene E-Mail-Adresse derselben Domain wie die der URL entspricht.

`  private static boolean emailHasSameDomain(String url, String context) {
        String domainUrl = getDomainName(url);
        return !StringUtils.isEmpty(domainUrl) && !StringUtils.isEmpty(context) && context.contains(domainUrl);

    }`

Mit der `getDomainName()` Methode finden wir die Domain der URL raus.

`
    private static String getDomainName(String url) {
        try {
            URI uri = new URI(url);
            String domain = uri.getHost();
            return domain.startsWith("www.") ? domain.substring(4) : domain;
        } catch (URISyntaxException | NullPointerException e) {
            return "";
        }
    }`



In dieser Methode überprüfen mittels eines regulären Ausdrucks, ob wir eine gültige E-Mail gefunden haben.
Der reguläre Ausdruck hierfür ist 
``` "([_A-Za-z0-9-]+)(\\.[_A-Za-z0-9-]+)*@[A-Za-z0-9-]+(\\.[A-Za-z0-9-]+)*(\\.[A-Za-z]{2,})" ```

Der erste Ausdruck ``` [_A-Za-z0-9-] ``` sagt uns, dass die E-Mail Adresse mit einem Buchstaben oder mit einer Zahl beginnen muss! (Beispiel: info....)

Der zweite Teil ```(\\.[_A-Za-z0-9-]+)``` sagt uns, dass optional noch nach den ersten Buchstaben bzw. Zahlen noch etwas folgen kann. (Beispiel infosupport...)

Der dritte Ausdruck ``` *@[A-Za-z0-9-] ``` ist der wichtige und sagt, dass die Email-Adresse mit @ enden muss UND dass die Domain mit A-Za-z0-9 anfangen muss. 

Der vierte Ausdruck ``` (\\.[A-Za-z0-9-]+) ``` besagt, dass die First Top Level Domain mit einem Punkt anfängt und danach Buchstaben (a-z) oder Zahlen (0-9) folgen müssen.

Der letzte Ausdruck ``` (\\.[A-Za-z]{2,}) ``` ist optional und checkt, ob eine Second Level Top Domain existiert(also com.tr oder com.au beispielsweise), diese muss mit einem Punkt anfangen und muss mindestens eine Länge von 2 haben (größer gleich 2).

Der Stern ``` * ``` überprüft, ob ein Ausdruck keinmal oder beliebig oft vorkommt. 

