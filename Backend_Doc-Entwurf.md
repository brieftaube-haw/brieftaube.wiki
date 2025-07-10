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
