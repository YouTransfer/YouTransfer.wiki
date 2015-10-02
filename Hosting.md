#### Ngrok

The easiest way to host YouTransfer from your local system is to use [Ngrok](http://ngrok.com). This will create a secure tunnel between your computer and the NGrok servers, exposing the YouTransfer application to the outside world. 

NGrok offers custom domains and secure connections using SSL, which is highly recommended.

#### Reverse Proxy

If you are hosting YouTransfer on your own servers, it is recommended that you add a reverse proxy in front of the application. There are several solutions available, like [HAProxy](http://www.haproxy.org), [Nginx](http://nginx.org) or [Apache Httpd](http://httpd.apache.org). 

A reverse proxy can be configured to support SSL, access rules and other security features which are not part of YouTransfer.