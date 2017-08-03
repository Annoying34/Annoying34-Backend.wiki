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

## /mail/header (get)
Statischer Rückgabewert: E-Mail Header für die Datenschutzauskunftsmail

## /mail/body (get)
Statischer Rückgabewert: E-Mail Body(Text) für die Datenschutzauskunftsmail

## /mail/addresses (post)
Es ist auch möglich, dass der User eine Liste von Mailaddressen sendet, die dann gecrawlt werden können. So muss der User seine Nutzerdaten nicht an uns übertragen.
```javascript
[ "email1@test.com", "email2@test.com",... ]
```

## /user (get)
Mittels Token kann der User identifiziert werden. Diesen bekommt der User nach dem /companies Post-Request. Als Rückgabewert bekommt der User eine Liste von Firmen, die er angeschrieben hatte.
`localhost:8080/user?token=<insert token here>`