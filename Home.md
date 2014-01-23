# Lavender

Lavender is a tool set for static resources. You can serve static resources packaged into your Java Web Applications via dedicated servers optimized for static resources delivery.

Lavender has two components:
* the publisher to upload resources to your content delivery servers
* the servlet filter to rewrite resource references

The typical scenario is this:

You create a new Java Web Application, packaging static resources into the respective war file. Everythings works fine. Later, you want to optimize resource handling in your application, you want to use optimized servers that support
* parallel requests
* far-future expires headers

You start using lavender:
* you setup optimized servers
* you add the publishing tool to your deployment process: resources from the war file will be synced to the docroot of your servers
* you add the servlet filter to your application: references to your resource (e.g. images tags in html) will be re-written to point to your servers.

Finally, you can shrink your war files by not packaging resources, the publisher can pick resources from svn instead of the war file.

TODO: Lavender is currently restricted to Pustefix Applications.