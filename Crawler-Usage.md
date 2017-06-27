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



