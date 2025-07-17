# Konzept der Kommunikation  
Die Hauptfunktion der Webanwendung ist das gezielte senden von Nachrichten zu einem anderen Benutzer, der einen Account in der Webanwendung hat. Dies funktioniert wie folgt:  
Der Benutzer erstellt einen Chat mit einem anderen Benutzer, dafür muss er den Benutzernamen kennen.  
Dieser Chat wird in der Datenbank gespeichert und dem Benutzer angezeigt, aber noch nicht dem Benutzer mit dem der Chat erstellt wurde.  
Dafür macht die Webanwendung regelmäßig ein Update und sendet eine Anfrage bis hin zur Datenbank und schaut, ob es neue Chats gibt, wenn ja, werden sie angezeigt.  
Wenn der Benutzer eine Nachricht in diesem Chat schreibt, wird diese in der Datenbank gespeichert und dem Benutzer angezeigt, aber noch nicht dem Benutzer mit dem der Chat erstellt wurde.  
Dafür macht die Webanwendung ebenfalls regelmäßig ein Update, indem eine Anfrage bis hin zur Datenbank gesendet wird, wobei geschaut wird, ob der Benutzer neue Nachrichten hat.  
Durch diese regelmäßigen Updates, muss das Backend nie eigenständig etwas zu dem Frontend senden, sondern gibt nur Antworten auf die Anfragen des Backends. Also muss das Backend die Adressen der laufendem Webanwendungen des Benutzers nicht speichern.  

<img width="1007" height="603" alt="image" src="https://github.com/user-attachments/assets/0241899a-532b-4ae6-b510-bd4af1eaeb84" />

  
# Datenmodell

![Datenmodell drawio](https://github.com/user-attachments/assets/77061631-0d35-4447-8cdb-44134d1d4491)







# Komponentendiagramm


![KomponentenDiagrammdrawio(2)](https://github.com/user-attachments/assets/591983f5-2148-4bc1-94e6-6deb835c5fbb)
  

# Architektur - Schichtenmodell

Für jede Komponente wird ein Schichtenmodell gebildet.  
  
**Facade**:  
In der Fassade sind die Schnittstellen nach außen implementiert. Diese Methoden werden direkt vom Frontend aufgerufen und liefern die Ergebnisse.  
Für jede Entität gibt es jeweils ein Interface und eine Implementierungsklasse, wo die Funktionen aus dem Interface implementiert werden.  
Die Fassade kann sich an allen unteren Schichten bedienen und ruft die Logik auf.  
  
**Logic**:  
In der Logik werden die Anwendungsfälle der Entität realisiert. Die Logik kann auf die Dataaccess und Common Schicht zugreifen.  
  
**Dataaccess**:  
In der Datenzugriffsschicht werden die Klassen der Entitäten implementiert und die zugehörigen Repositories (Schnittstellen zur Datenbank) realisiert.  
In den Repositories sind Methoden enthalten, die Queries in die Datenbank ermöglichen. Diese Schicht hat Zugriff auf die Common-Schicht, aber keine andere.  
  
**Common**:  
In der Common-Schicht werden benötigte Datentypen und Exception-Typen realisiert, welche in allen Schichten benutzt werden können. Diese Schicht hat keinen Zugriff auf andere Schichten.  
