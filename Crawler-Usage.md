```JAVA
Spider spider = new Spider();
try {
    spider.search("http://www.mi.fu-berlin.de/inf/groups/ag-si/members/index.html");
} catch (IOException e) {
    // TODO Auto-generated catch block
    e.printStackTrace();
}
```

# Crawler Usage
Der Crawler requested eine URL. Die URL wird eine "pagestoVisit" Liste gepackt. Dann sucht ausgehend von dieser URL  der Crawler nach weiteren Seiten, die auf dieser URL zu finden sind und fügt diese der LinkedList (namens links) hinzu. 

```JAVA
Elements linksOnPage = htmlDocument.select("a[href]");

				for (Element link : linksOnPage) {
					this.links.add(link.absUrl("href"));
				}

```

Dann wird ein BufferedReader erstellt

``` JAVA
BufferedReader bufferreader = new BufferedReader(new InputStreamReader(urlbuffer.openStream()));
```
Wir deklarieren einen String mit ``` JAVA  someString = bufferreader.readLine()) ```
und geben diesen String als Schleifenkopf in eine while-Schleife rein und bleiben in der Schleife solange, bis somestring == null ist.
```JAVA
while ((someString = bufferreader.readLine()) != null) {
					String email = leg.searchFormail(someString);
                                        ...}
```

```JAVA
leg.searchFormail(someString) 
``` 
bedeutet, dass wir in der anderen Klasse, von der wir schon eine Instanz gebildet hatten mit 
```  Spiderleg leg = new Spiderleg(); ```

 die Methode 
```  searchFormail()``` 
aufrufen.

In dieser Methode überprüfen mittels eines regulären Ausdrucks, ob wir eine gültige E-Mail gefunden haben.
Der reguläre Ausdruck hierfür ist 
``` "([_A-Za-z0-9-]+)(\\.[_A-Za-z0-9-]+)*@[A-Za-z0-9-]+(\\.[A-Za-z0-9-]+)*(\\.[A-Za-z]{2,})" ```

Der erste Ausdruck ``` [_A-Za-z0-9-] ``` sagt uns, dass die E-Mail Adresse mit einem Buchstaben oder mit einer Zahl beginnen muss! (Beispiel: info....)

Der zweite Teil ```(\\.[_A-Za-z0-9-]+)``` sagt uns, dass optional noch nach den ersten Buchstaben bzw. Zahlen noch etwas folgen kann. (Beispiel infosupport...)

Der dritte Ausdruck ``` *@[A-Za-z0-9-] ``` ist der wichtige und sagt, dass die Email-Adresse mit @ enden muss UND dass die Domain mit A-Za-z0-9 anfangen muss. 

Der vierte Ausdruck ``` (\\.[A-Za-z0-9-]+) ``` besagt, dass die First Top Level Domain mit einem Punkt anfängt und danach Buchstaben (a-z) oder Zahlen (0-9) folgen müssen.

Der letzte Ausdruck ``` (\\.[A-Za-z]{2,}) ``` ist optional und checkt, ob eine Second Level Top Domain existiert(also com.tr oder com.au beispielsweise), diese muss mit einem Punkt anfangen und muss mindestens eine Länge von 2 haben (größer gleich 2).

Der Stern ``` * ``` überprüft, ob ein Ausdruck keinmal oder beliebig oft vorkommt. 

