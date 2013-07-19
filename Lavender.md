Static resource handling for Java Webapps.

Resources (from the war or separate svn locations) are published to special servers. References to them are adjusted at runtime; during development to point to the original source; in production to point to the special servers.

Prerequisites
* Java 7
* Servlet 3 (e.g Tomcat 7)