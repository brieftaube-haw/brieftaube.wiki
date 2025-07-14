# Schnittstellen

## user-facade

### POST /api/user/register

Registriert einen neuen Benutzer

#### Request body 

{
  "benutzerName": "string",    
  "password": "string",          
  "passwordConfirm": "string"   
}

#### Response

| code | Description |
-------|------------------------------- |
| 200 | OK, Benutzer wurde erstellt/registriert |
| 400 | Bad Request, benutzername existiert schon, oder Passwort confirm stimmt nicht überein |

--------

### POST /api/user/login

Loggt einen Benutzer ein, der schon registriert ist.

#### Request Body
{
  "id": 0,
  "benutzerName": "string",
  "emailAdresse": {
    "lokalTeil": "string",
    "subDomain": "string",
    "hostname": "string",
    "topLevelDomain": "string"
  },
  "password": "string"
}

#### Response

| code | Description |
-------|------------------------------- |
| 200 | Ok, der Benutzer ist authoriziert und wurde eingeloggt |
| 400 | Bad Request, das Passwort und der benutzername stimmen nicht überein |

--------

### GET /api/user/exist

Überprüft ob ein Benutzer existiert

#### Parameter

- userId (int64)   die Id des Users

#### Response

| code | Description |
-------|------------------------------- |
| 200 | Ok, es wird noch ein bool mitgeschickt der angibt ob der User existiert |
-------

## nachrichten-facade

### POST /api/message/create_new

Erstellt eine neue Nachricht

#### Request Body
{
  "nachricht": "string",      der Text der Nachricht
  "chatId": 0,                wird im Backend erstellt
  "senderName": "string"      der Benutzername des senders der Nachricht
}


#### Response 

| code | Description |
-------|------------------------------- |
| 200 | Ok, die nachtricht wurder erfolgreich erstellt und gespeichert |
--------
## chat-facade

### POST /api/chat/create

Erstellt einen Chat

#### Request Body
{
  "benutzerName": "string",
  "teilnehmerName": "string"
}

#### Response

| code | Description |
-------|------------------------------- |
| 200 | Ok, es wurde ein neuer Chat erstellt und gespeichert |
| 400 | bad Request, ein der beiden Teilnehmer existieren nicht |
--------
### GET /api/chat
Gibt den Chat zurück mit der Id

#### Parameter

chatId (integer)

#### Response

| code | Description |
-------|------------------------------- |
| 200 | Ok, gibt den Chat im body zurück|
| 400 | bad Request, es existiert kein Chat mit dieser Id |
-----

### POST /api/chat/get_new

gibt allen neuen Chats vom Benutzer wieder die er noch nicht hat

#### Request Body

{
  "benutzerName": "string",
  "chatIds": [
    0
  ]
}

#### Response

| code | Description |
-------|------------------------------- |
| 200 | Ok, gibt ein array wieder mit allen neuen Chats, wenn es keine neuen gibt ein leeres Array |
| 400 | bad request, wenn der benutzer nicht existiert |
------

## GET /api/chat/get_msgs

gibt alle Nachrichten eines Chats wieder

##### Parameter

chatId (integer)

#### Respone

| code | Description |
-------|------------------------------- |
| 200 | Ok, gibt im body ein array mit allen Nachrichten wieder, wenn es noch keine Nachrichten gibt ein leeres array |
| 400 | bad request, der chat existiert nicht |
-------

### POST /api/chat/all

gibt alle Chats wieder von einem benutzer

#### Parameter

benutzername (string)

#### Response 
| code | Description |
-------|------------------------------- |
| 200 | Ok, ein array mit allen Chats im Body |
| 400 | bad Request, der Benutzer existiert nicht |



### GET api/chat/get_new_msgs_by_chat

um sich die neuesten Nachrichten aus einen bestimmten Chat zu holen

#### Parameter 
chatId (integer)           die Id des Chats von den man neuen Nachrichten erhalten möchte
lastMessageId (integer)    die Id der neueste Nachricht die man aktuell hat


#### Response

| code | Description |
-------|------------------------------- |
| 200 | Ok, gibt im Body eine Liste mit den neuen Nachrichten wieder, wenn es keinen neuen gibt eine leere. |
| 400 | Bad request, ein Chat mit dieser Id existiert nicht |
---------

### GET /api/chat/get_new_msgs

um sich die neuesten Nachrichten von bestimten Chats zuholen

#### Parameter

chatIds (array[integer])          eine Liste mit den Ids der chats
lastMessageIds (array[integer])   eine Liste mit den ids der neueste zurzeit bekannt nachrichten in den chats.

#### Response

| code | Description |
-------|------------------------------- |
| 200 | Ok, eine Map mit den chat ids und den dazugehörigen neuen nachrichten in einer Liste|
| 400 | bad request, wenn die beiden arrays unterschiedlich groß sind |
--------

### POST /api/chat/update_chats

Gibt alle neuen Nachrichten pro Chat zurück, anhand einer letzten Nachricht

#### Request Body
{
  "chatIds": [
    0
  ],
  "lastNachrichtIds": [
    0
  ]
}

#### Response 

| code | Description |
-------|------------------------------- |
| 200 | Ok, | Map, mit den Chats Id die auf den neuen Nachrichten gemappet werden|
| 400 | bad request, die größe der listen von chatIds und lastNachrichtIds müssen gleich groß sein |
--------




