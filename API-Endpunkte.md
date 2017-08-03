# API Endpunkte
## /companies (get)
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

## /companies (post)
Der Companies-Post Request löst die Email und Tokengenierung und den Mailversand aus. Folgende Parameter sind in Header zu übergeben
* `name`
* `email`
* `password`
* `smtpUrl` (optional)


## /companies (put)
Es gibt die Möglichkeit, dass der Nutzer über die Schnittstelle selbst Companies anlegen kann. Folgende Parameter sind notwendig:
* `name`
* `email`

Desweiteren muss im HTML-Body die Liste von Companys übergeben werden. Es werden nur Emails gesendet, bei Companies, die selectiert wurden. Im Anschluss wird der User gespeichert und ein Token für den späteren Zugriff generiert.

## /user (get)
Die User-Api ist noch nicht vollständig implementiert. Momentan kann man jediglich den Token überprüfen. Die kann man mit folgenden Request erledigen: <br>
`localhost:8080/user?token=<insert token here>`