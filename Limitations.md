# Known Limitations #

* Server must be allowed to execute [Java Cryptography Extension](http://www.oracle.com/technetwork/java/javase/downloads/jce8-download-2133166.html)
* If the user's mail provider is not present in the [Thunderbird ISP Database](https://support.mozilla.org/en-US/kb/isp-database), there is no convenient way for her to crawl her mails (manual editing of requests necessary).
* Crawler uses a priolist that has to be improved in order to find more valuable mails.
* `MAX_PAGES_TO_SEARCH` could be set to a less value that doesn't deliver the mail adress
* A higher `MAX_PAGES_TO_SEARCH` value could cause perfomance problems (takes too much time to crawl)