# Server Struktur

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