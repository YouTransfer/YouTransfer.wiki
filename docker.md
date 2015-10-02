If you wish to install YouTransfer in your own environment without any modifications, the [Docker image](http://hub.docker.com/r/remie/youtransfer/) is the most quick and easy approach. Simply [install docker](https://docs.docker.com/installation/) and run:

`docker pull remie/youtransfer`

You can run the application with the following command:

````
docker run -d 
-v [path_to_upload_folder]:/opt/youtransfer/uploads 
-v [path_to_config.json]:/opt/youtransfer/config.json 
-v [path_to_settings.json]:/opt/youtransfer/settings.json 
-p 80:5000 
remie/youtransfer
````

You can now connect to YouTransfer by browsing to http://[docker_host_ip]/

N.B. the `config.json` file is the application configuration. This is static information: it cannot be modified on runtime. In addition, it is a placeholder for default values of user settings. The `settings.json` file contains all settings that can be adjusted through the web interface. It is recommended to store this outside the Docker container for persistance.

#### Security warning

The YouTransfer application does not support SSL (https) for secure transfer or access control. If you wish to implement SSL, you will have to expose the application using a reverse proxy. There are several solutions available, like [HAProxy](http://www.haproxy.org), [Nginx](http://nginx.org) or [Apache Httpd](http://httpd.apache.org).