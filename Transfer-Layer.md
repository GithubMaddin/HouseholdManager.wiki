# Transfer Layer

## API

### Authentifizierung

Beim Anmelden wird dem Nutzer ein sitzungs-basierter Schlüssel mitgeteilt(`auth-key`). Dieser wird in jedem Header der Anfrage mitgesendet.

Generell lässt sich die API über `hostname/api/` aufrufen.
Dabei wird generell zwischen dem senden von Befehlen und der senden von Daten unterschieden.

### GET Anfrage

Über einen GET-HTTP-Header lassen sich einfache Befehle ohne Zugabe von Daten verschicken. (Brauchen wir das?)

```HTTP
GET /api/?example_command&option=1 HTTP1.1
Host: hostname
Auth-Key: 1A2B3C4D5E
...
```

#### Befehl:

### POST Anfrage

Über einen POST-HTTP-Header lassen sich größere Daten und Befehlsmengen (zum Beispiel zum Datenbankabgleich) verschicken.

```HTTP
POST /api/ HTTP1.1
Host: hostname
Auth-Key: 1A2B3C4D5E
Content-Type: application/json
[
    {"action":"example_command",
      "option":1}
]
```

#### Befehl: Anmelden eines Nutzers

> Bei diesem Befehl wird im Header kein Auth-Key benötigt.
*Anfrage*
```JSON
[
  {"action":"login",
    "username":"admin",
    "password":"1234"
  }
]
```
*Antwort*
```JSON
{
  "user":{
    "Auth-Key":"A1B2C3D4E5"
  }
}
```

#### Befehl: Abmelden eines Nutzers
```JSON
[
  {"action":"logout"}
]
```
#### Befehl: Lokale Datenbank aktualisieren

*Anfrage*
```JSON
[
  {"action":"update",
    "last":1290000,
    "database":"list",
    "extra":{

    }
  }
]
```
*Anwort*
```JSON
{
  "update":[
    {"action":"changed",
       "id":123456,
       "data":{
         
       }
    } 
  ]
}
```

#### Befehl: Globale Datenbank aktualisieren