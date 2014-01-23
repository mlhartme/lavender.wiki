# Lavender

Lavender is a tool set for static resources. It enables you to serve static resources for your Java Web Applications via dedicated servers.

Lavender has two components:
* a _publisher_ to upload resources to your dedicated servers
* a _servlet filter_ to rewrite resource references

The typical scenario is this:

You create a new Java Web Application, packaging static resources into the respective war file. Fine. Later, you want to optimize resource handling in your application, you want to use dedicated servers that support
* parallel requests
* far-future expires headers

You start using lavender:
* you setup dedicated servers
* you add the publishing tool to your deployment process: resources from the war file will be synced to the docroot of your servers
* you add the servlet filter to your application: references to your resource (e.g. images tags in html) will be re-written to point to your servers.

Finally, you can shrink your war files by not packaging resources into it; the publisher can pick resources from svn instead of the war file.

TODO: Lavender is currently restricted to [Pustefix Applications](http://pustefix-framework.org).

## Setup

Add Lavender to your pom.xml:

     <dependency>
       <groupId>net.oneandone</groupId>
       <artifactId>lavender</artifactId>
       <version>2.0.1</version>
     </dependency>

Add the Servlet Filter to your web.xml:

      <filter>
        <filter-name>Lavender</filter-name>
        <filter-class>net.oneandone.lavender.filter.Lavender</filter-class>
      </filter>
      <filter-mapping>
        <filter-name>Lavender</filter-name>
        <url-pattern>/*</url-pattern>
      </filter-mapping>

Add WEB-INF/lavender.properties.

Optionally, you can configure logging for the category `net.oneandone.lavender`.




