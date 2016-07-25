
1. Download the bundle from [here](https://drive.google.com/a/strandls.com/file/d/0ByOwT7GPIoZeMm5SVGxOZHZVbDg/view?usp=sharing). <br>
1. Install  [MySql](http://dev.mysql.com/downloads/). <br>
  ` sudo apt-get install mysql-server`
1. Create Databases. <br>
   `mysql -u root -p < $server_bundle/ServerApps/db/mysql_database_schema.sql`
1. Install Tomcat. <br>
   `wget http://www.us.apache.org/dist/tomcat/tomcat-7/v7.0.65/bin/apache-tomcat-7.0.65.tar.gz` <br>
     `tar -xvzf apache-tomcat-7.0.65.tar.gz`
    or,
     `sudo apt-get install tomcat7`
1. Install Apache
    `sudo apt-get install apache2`
1. Enable apache modules
    `sudo a2enmod  proxy proxy_ajp proxy_http rewrite deflate headers proxy_balancer proxy_connect proxy_html`
1. Add new virtual host for imanage by copying 000-default.conf to imanage.conf and add the following lines to it

        ProxyPreserveHost On
        ProxyRequests Off
        ProxyPass / http://localhost:8080/
        ProxyPassReverse / http://localhost:8080/
     
1. Enable imanage virtual host
    `sudo a2ensite imanage.conf`
1. Restart apache server
1. Export JAVA_HOME in System Environment. <br>
   `export JAVA_HOME=JAVA_HOME_PATH`
1. Move iManage webapp in the $server_bundle/WebApps to tomcat/webapps. 
  1. Update Database related properties in context.xml. <br> ` verify database url, database driver, database username and password`
  1. Create following directories on the server machine and update the corresponding locations in context.xml. <br> `log_storage, storage_root, movie_storage, image_cache_storage, task_log_storage, backup_storage, export_storage, zoom_storage`
1. Move solr webapp in the $server_bundle/WebApps/ to tomcat/webapps. 
  1. Create a directory to store solr_data. 
  1. Update solr/home path in solr/WEB-INF/web.xml with the created directory
1. Extract cache-deploy in $server_bundle/ServiceApps. Update icache.properties for Logging.
1. Extract worker-deploy in $server_bundle/ServiceApps. Update iworker.properties for Logging, Cache, Service, Solr, Database properties.
1. Start cache.<br>
   Run the script `run-cache.sh` in cache-deploy <br> `nohup ./run_cache.sh&`
1. Start tomcat. <br> Run the script startup.sh in tomcat/bin <br>
1. Start worker.<br>
     Run the script ` run-worker.sh` in worker-deploy. <br> `nohup ./run_worker.sh&`
1. Server should be up at http://localhost:8080/iManage
1. login using the admin credentials present in context.xml.
  1. create users and projects



## Deployment Instructions:

Here are the detailed instructions for deployment.

### Server

1. Copy the webapps to tomcat 7. 
1. Update the following properties files
  1. iManage
    1. context.xml
  1. solr
    1. WEB-INF/web.xml
    1. specify solr/home
  1. tileviewer
    1. WEB-INF/client.properties 
      1. clientID - Get using openImaDis Admin interface
      1. cacheDir - Provide the directory path

### Desktop
 1. Unzip the bundle and run acquisition client using the shell-script.
 1. Follow [these](https://github.com/strandls/openimadis/wiki/Upload Service) instructions to start the upload service
 1. Follow [these](https://github.com/strandls/openimadis/wiki/Using APIs) instructions to write an application using the client API
 1. Follow [these](https://github.com/strandls/openimadis/wiki/Publish Application) instructions to publish a local application to the web UI.