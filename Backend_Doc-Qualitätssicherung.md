# Qualitätssicherung

## Unit-Tests  
Um die Qualität des Programms zu testen, wird das Backend mit JUnit Tests getestet.  
  
Die Fassaden Methoden werden strukturiert mit RestAssured getestet, dafür werden die Testdaten zuerst erstellt und in die Datenbank geladen.  
Als nächstes werden, wenn nötig, die test-spezifischen Daten, wie zum Beispiel die Parameter (Request-Bodies oder Params) erstellt, und dann wird mit RestAssured, die zu testende Methode aufgerufen und dann die erwartete Response überprüft.  
Wenn nötig, wird zuletzt noch der Inhalt des Response-Body's auf korrekte Werte überprüft.  
Nach dem Testen werden die Testdaten wieder aus der Datenbank entfernt.  
  
Die Anwendungsfälle (Use Cases) separat getestet, auch wenn sie meistens schon für die Fassadentest implizit getestet werden.  
Hier werden die Testdaten ebenfalls zuerst in die Datenbank geladen und nach dem Testen wieder entfernt.
Das Testen erfolgt durch Assertion-Tests.  