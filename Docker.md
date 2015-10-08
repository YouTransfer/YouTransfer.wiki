If you wish to install YouTransfer in your own environment without any modifications, the [Docker image](http://hub.docker.com/r/remie/youtransfer/) is the most quick and easy approach. Simply [install docker](https://docs.docker.com/installation/) and run:

`docker pull remie/youtransfer:stable`

You can run the application with the following command:

````
docker run -d 
-v [path_to_upload_folder]:/opt/youtransfer/uploads 
-v [path_to_config_folder]:/opt/youtransfer/config 
-p 80:5000 
remie/youtransfer:stable
````

You can now connect to YouTransfer by browsing to http://[docker_host_ip]/

#### YouTransfer configuration
The config folder contains two files: the `config.json`, which is the application configuration, and the `settings.json` file. 

The `config.json` file contains static information: it cannot be modified on runtime. In addition, it is a placeholder for default values of user settings. The `settings.json` file contains all settings that can be adjusted through the web interface. It is recommended to store the config folder outside the Docker container for persistance.

You can also use a data container to persist the configuration. Please refer to the [Docker documentation](https://docs.docker.com/userguide/dockervolumes/) and [this excellent tutorial](https://medium.com/@ramangupta/why-docker-data-containers-are-good-589b3c6c749e) for more information on data containers.

#### Security warning

The YouTransfer application does not support SSL (https) for secure transfer or access control. If you wish to implement SSL, you will have to expose the application using a reverse proxy. There are several solutions available, like [HAProxy](http://www.haproxy.org), [Nginx](http://nginx.org) or [Apache Httpd](http://httpd.apache.org).