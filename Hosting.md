You can run YouTransfer stand-alone by simply downloading the [latest release](https://github.com/remie/YouTransfer/releases).  
Unpack the file and run it using `PORT=80 npm start`.

This requires [NodeJS](http://nodejs.org) to be installed and you might need root/administrator privileges on your system.

The YouTransfer application does not implement any access control, not does it support SSL. For security reasons, it is therefor recommended to use any of the suggestions listed below.

#### Ngrok

The easiest way to host YouTransfer from your local system is to use [Ngrok](http://ngrok.com). This will create a secure tunnel between your computer and the NGrok servers, exposing the YouTransfer application to the outside world. 

NGrok offers custom domains and secure connections using SSL, which is highly recommended.

#### Heroku, Microsoft Azure, Amazon AWS or Google Cloud

If you do not feel strongly about running YouTransfer on your private servers behind the firewall with secure storage, it is also an option to use services like [Heroku](http://www.heroku.com), [Microsoft Azure](http://azure.com), [Amazon AWS](http://aws.amazon.com) or [Google Cloud](https://cloud.google.com). With the option to store your files remotely, YouTransfer can easily run on any of these platforms.

Please make sure to track issues [#92](https://github.com/remie/YouTransfer/issues/92) and [#93](https://github.com/remie/YouTransfer/issues/93), which will implement an SFTP storage provider and encrypted file storage. This will enable you to run YouTransfer on any of these cloud platforms whilst still having the ability to leverage security storage.

#### Reverse Proxy

If you are hosting YouTransfer on your own servers, it is recommended that you add a reverse proxy in front of the application. There are several solutions available, like [HAProxy](http://www.haproxy.org), [Nginx](http://nginx.org) or [Apache Httpd](http://httpd.apache.org). 

A reverse proxy can be configured to support SSL, access rules and other security features which are not part of YouTransfer.

For more information on how to configure a reverse proxy:
- [How To Use Apache HTTP Server As Reverse-Proxy Using mod_proxy Extension](https://www.digitalocean.com/community/tutorials/how-to-use-apache-http-server-as-reverse-proxy-using-mod_proxy-extension)
- [How To Configure Nginx as a Reverse Proxy](https://www.digitalocean.com/community/tutorials/how-to-configure-nginx-as-a-reverse-proxy-for-apache)
- [HAProxy as a static reverse proxy for Docker containers](http://oskarhane.com/haproxy-as-a-static-reverse-proxy-for-docker-containers/)
- [Using HAproxy as a reverse proxy](http://redmine.webtoolkit.eu/projects/wt/wiki/Using_HAProxy_as_a_reverse_proxy)