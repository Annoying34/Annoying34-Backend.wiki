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
man kann auch die Email, Passwort und optional die imap-url übergeben und so die zurückgebene Liste um persönliche Einstellungen erweitern.
die Parameter sind:
* `email`
* `password`
* `imapURL`
