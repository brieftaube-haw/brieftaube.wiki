# Implementierung der Kernfunktionalitäten
  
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
  
### Nachrichten erhalten