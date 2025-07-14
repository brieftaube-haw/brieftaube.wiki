# Einleitung

### Brieftaube

"Brieftaube" ist eine Webanwendung, die innerhalb des Netzes der HAW Hamburg unter http://141.22.11.71/ erreichbar ist.  
Man kann sich mit dem Netz auch außerhalb der HAW Hamburg über eduVPN verbinden.  
Innerhalb der Webanwendung können Benutzer Accounts erstellen und mit anderen Benutzern in Chats Nachrichten versenden.

Das Backend wurde in Java mit dem Framework Spring entwickelt und benötigt eine Java Version 17.  
Hinweis: Der Benutzer benötigt nicht diese Java Version, da er die Anwendung durch einen Browser ausführt, während das Backend und Frontend auf einem Server läuft.

#### Spring Framework

Das Spring Framework ist ein quelloffenes Framework für die Java-Plattform, das die Entwicklung von Unternehmensanwendungen vereinfachen soll.  
Es bietet eine umfassende Infrastruktur für die Erstellung robuster, skalierbarer und wartbarer Anwendungen, indem es Entwicklern ermöglicht, sich auf die Geschäftslogik zu konzentrieren, anstatt sich mit der zugrunde liegenden Infrastruktur auseinandersetzen zu müssen.  

Spring Boot ist eine Erweiterung des Spring Frameworks, welche verwendet wird, weil sie die Erstellung eigenständiger, produktionsbereiter Anwendungen vereinfacht.  
Außerdem bietet Spring Unterstützung für verschiedene Datenbanktechnologien und vereinfacht die Datenzugriffsfunktionen. In diesem Projekt wird Spring JPA Repository verwendet.  
Für die Webanwendung ist Kommunikation zwischen Front- und Backend unverzichtbar, hierfür werden REST APIs verwendet.   