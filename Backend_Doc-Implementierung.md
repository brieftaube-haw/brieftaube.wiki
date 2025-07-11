# Implementierung der Kernfunktionalitäten
Alle Fassaden-Methoden liefern eine 'ResponseEntity' als Ergebnis zum Frontend. Wenn alles gut läuft, wird die 'ResponseEntity' 'ok' übergeben mit einem Body der benötigten Ergebniswerten.  
Wenn ein Fehler auftritt wird 'badRequest' mit einer Fehlernachricht im 'body' ausgegeben.  
  
## Registrierung & Login
### Registrierung
Für die Registrierung wird ein Datentyp Registrierungsformular erstellt, der die Attribute vom Typ String Benutzername, Passwort und das wiederholte Passwort enthält.  
Dies ist das Format der Daten, die der Benutzer bei der Registrierung angeben muss.  
Damit die Registrierung erfolgreich ist, darf der Benutzername nicht bereits vergeben sein und das wiederholte Passwort muss mit dem Passwort übereinstimmen, ansonsten wird eine "RegistrierungsFormularException" geworfen, welche abgefangen wird, und dem Benutzer eine entsprechende Fehlernachricht übermittelt.  
Bei erfolgreicher Registrierung wird ein Benutzer erstellt und in der Datenbank mit den Attributen Benutzername und Passwort gespeichert. Hierbei ist das Passwort noch nicht verschlüsselt, also ist das Programm für eine sichere, diskrete Zusammenarbeit noch nicht geeignet.  
  
### Login
Um sich anzumelden (Login) gibt der Benutzer den Benutzernamen und Passwort an. Anschließend wird der Benutzer anhand dem Benutzernamen in der Datenbank gesucht, falls er nicht gefunden wird, wird eine "UserDoesntExistException" geworfen, welche abgefangen wird, und dem Benutzer wird eine entsprechende Fehlernachricht übermittelt.  
Im Falle, dass der Benutzername gefunden wird, wird das übermittelte Passwort mit dem tatsächlichen Passwort verglichen. Wenn diese nicht übereinstimmen wird hier eine "IncorrectPasswordException" geworfen, abgefangen und dem Benutzer eine entsprechende Fehlernachricht übermittelt.  
Wenn das Passwort korrekt war, wird der Benutzer angemeldet und erhält Zugriff auf die Webanwendung.  
  
## Chats erstellen
Wenn sich der Benutzer angemeldet hat, werden ihm die Chats angezeigt, die er bereits hat.  
Um neue Chats zu erstellen, muss der Benutzer den Benutzernamen des Benutzers angeben, mit dem er einen Chat erstellen möchte.  
Dies schlägt fehl, wenn der Benutzername nicht in der Datenbank ist und wenn bereits ein Chat mit dem Benutzer existiert.  
Ansonsten wird der neue Chat erstellt in der Datenbank gespeichert und dem Benutzer angezeigt.  
Damit der Chat auch für den anderen Benutzer angezeigt wird, wird regelmäßig eine Anfrage vom Frontend in das Backend geschickt, wobei eine Liste aller IDs der Chats, die der Benutzer bereits hat, übermittelt wird.  
Im Backend werden alle Chats, die der Benutzer in der Datenbank hat, ausgelesen und mit der übergebenen Liste werden die IDs verglichen. Die Chats, die nicht in der Liste vertreten sind, sind die Chats, die der Benutzer noch nicht angezeigt bekommt, und die werden ihm übergeben und angezeigt.  
  
## Nachrichten verschicken
### Nachrichten erstellen
Um eine Nachricht in einem Chat zu erstellen, schreibt der Benutzer eine Nachricht und klickt auf Senden. Das Frontend schickt dann ein Objekt "NachrichtErstellung" als Payload mit dem API Aufruf an das Backend. "NachrichtErstellung" ist ein Datentyp, dessen Parameter ein String des Textes der Nachricht ist, die ID des Chats als Long und der Benutzername des Senders als String.  
Das Backend überprüft dann, ob die Nachricht erstellt werden kann. Dafür muss der Chat mit der übergebenen ID in der Datenbank existieren und der Sender Teilnehmer des Chats sein.  
Falls dies nicht der Fall ist, kann diese Nachricht nicht erstellt werden und wird dem Benutzer auch nicht angezeigt.  
Im Falle, dass die Nachricht korrekt empfangen wird, wird sie erstellt, in der Datenbank gespeichert und dem Benutzer angezeigt.  
  
### Neue Nachrichten erhalten
Damit der andere Benutzer im Chat, erstellte Nachrichten erhält, schickt das Frontend regelmäßig eine Anfrage nach neuen Nachrichten in das Backend.  
Hierfür schickt das Frontend ein Objekt vom Datentyp "UpdateChatsFormular", welcher als Attribute eine Liste von allen Chat IDs und eine Liste von den IDs der letzten Nachrichten pro Chat enthält.  
Im Backend werden dann in der Datenbank alle Nachrichten pro übergebenen Chat anhand der Chat ID herausgesucht und alle Nachrichten ab der übergebenen letzten Nachricht in eine HashMap gespeichert, die Liste von neuen Nachrichten sind der 'value' Teil und der 'key' ist die ID des zugehörigen Chats.  
Sobald alle neuen Nachrichten in der HashMap gespeichert wurden, wird die HashMap zurückgegeben.  