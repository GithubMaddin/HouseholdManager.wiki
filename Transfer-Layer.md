# Transfer Layer

## Authentifizierung

Beim Anmelden wird dem Nutzer ein sitzungs-basierter Schlüssel mitgeteilt(`auth-key`). Dieser wird in jedem Header der Anfrage mitgesendet.

## Anfrage

Über einen POST-HTTP-Header lassen sich größere Daten und Befehlsmengen (zum Beispiel zum Datenbankabgleich) verschicken.

```HTTP
POST /api/ HTTP1.1
Host: hostname
Auth-Key: 1A2B3C4D5E
Content-Type: application/json
{
  "action":"example_command",
  "option":1
}
```

### Befehl: Anmelden eines Nutzers

> Bei diesem Befehl wird im Header kein Auth-Key benötigt.

**Anfrage**
```JSON
{
  "action":"login",
  "username":"admin",
  "password":"1234"
}
```
| Parameter | Beschreibung | Optional |
|-----------|--------------|----------|
| `action` | `login` | Nein |
| `username` | Nutzername | Nein |
| `password` | Passwort | Nein |

**Antwort**
```JSON
{
  "auth-key":"A1B2C3D4E5"
}
```

| Parameter | Beschreibung |
|-----------|--------------|
| `auth-key` | Authentifizierungscode, der zu weiteren Aufrufen benötigt werden |

### Befehl: Abmelden eines Nutzers
```JSON
{
  "action":"logout"
}
```
| Parameter | Beschreibung | Optional |
|-----------|--------------|----------|
| `action` | `logout` | Nein |

### Befehl: Lokale Datenbank aktualisieren

**Anfrage**
```JSON
{
  "action":"update",
  "last":1290000,
  "database":"list",
  "extra":{
  }
}
```
| Parameter | Beschreibung | Optional |
|-----------|--------------|----------|
| `action` | `update` | Nein |
| `last` | Zeitpunkt, seit dem die Datenänderungen geladen werden sollen | Ja |
| `database` | Auswahl der Datenbank, welche geladen werden soll.  <ul><li>list</li><li>todo</li></ul> | Nein |
| `extra` | Datenbank spezifisch zum Beispiel zur genaueren Auswahl der Datensätze | Ja |

**Anwort**
```JSON
{
  "database":"list",
  "updates":[
    {"action":"changed",
       "id":123456,
       "data":{
         
       }
    },
    {"action":"removed",
       "id":123456
    }
  ]
}
```
| Parameter | Beschreibung |
|-----------|--------------|
| `database` | Name der Datenbank |
| `updates` | Liste der Datensätze |
| `id` | Die ID des Datenbankeintrags |
| `action` | <ul><li>`changed`, Datensatz würde geändert oder neu erstellt</li><li>`removed`, Datensatz würde gelöscht</li></ul> |
| `data` | Die zusätzlichen Daten des Datensatzes |

### Befehl: Globale Datenbank aktualisieren

**Anfrage**
```JSON
{
  "action":"upgrade",
  "database":"list",
  "upgrades":[
    {"action":"changed",
       "id":123456,
       "data":{
         
       }
    },
    {"action":"removed",
       "id":123456
    }
  ]
}
```
| Parameter | Beschreibung | Optional |
|-----------|--------------|----------|
| `action` | `upgrade` | Nein |
| `database` | Auswahl der Datenbank, welche geladen werden soll.  <ul><li>list</li><li>todo</li></ul> | Nein |
| `upgrades` | Liste der geänderten Elemente | Nein |
| `id` | Die ID des Datenbankeintrags | Nein |
| `action` | <ul><li>`changed`, Datensatz würde geändert oder neu erstellt</li><li>`removed`, Datensatz würde gelöscht</li></ul> | Nein |
| `data` | Die zusätzlichen Daten des Datensatzes | Ja |
