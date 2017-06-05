# Quick Deployment
1. Download the bundle from [here](https://drive.google.com/file/d/0BzfMMaJugSVTbVVpQThVa0t4Y1k/view?usp=sharing). <br>
1. Install  [MySql](http://dev.mysql.com/downloads/). <br>
  ` sudo apt-get install mysql-server`
1. Create Databases. <br>
   `mysql -u root -p < $server_bundle/ServerApps/db/mysql_database_schema.sql`
1. Install Tomcat. <br>
   `wget http://www.us.apache.org/dist/tomcat/tomcat-7/v7.0.65/bin/apache-tomcat-7.0.65.tar.gz` <br>
     `tar -xvzf apache-tomcat-7.0.65.tar.gz`
    or,
     `sudo apt-get install tomcat7`
1. Export JAVA_HOME in System Environment. <br>
   `export JAVA_HOME=JAVA_HOME_PATH`
1. update server.properties with the directory paths on the server machine. Run deploy.sh present in ServerBundle. This script will do the following.
   1. Moves iManage webapp in the $server_bundle/WebApps to tomcat/webapps. 
   1. Updates Database related properties in context.xml. <br> ` verify database url, database driver, database username and password`
   1. Creates following directories on the server machine and update the corresponding locations in context.xml. <br> `log_storage, storage_root, movie_storage, image_cache_storage, task_log_storage, backup_storage, export_storage, zoom_storage`
   1. Moves solr webapp in the $server_bundle/WebApps/ to tomcat/webapps. 
   1. Creates a directory to store solr_data. 
   1. Updates solr/home path in solr/WEB-INF/web.xml with the created directory
   1. Extracts cache-deploy in $server_bundle/ServiceApps. Update icache.properties for Logging.
   1. Extracts worker-deploy in $server_bundle/ServiceApps. Update iworker.properties for Logging, Cache, Service, Solr, Database properties.
1. Start cache.<br>
   Runs the script `run-cache.sh` in cache-deploy <br> `nohup ./run_cache.sh&`
1. Start tomcat. <br> Run the script startup.sh in tomcat/bin <br>
1. Start worker.<br>
     Run the script ` run-worker.sh` in worker-deploy. <br> `nohup ./run_worker.sh&`
1. Once the deployment is scuccessful, server should be up at http://localhost:8080/iManage/standard/login.html
1. login as "administrator" using the password present in context.xml.
1. Use the "Administrator" interface to create users and projects as described [here](Getting Started)

# Deployment Steps on AWS ECE tried on 1-June-17)

1. Launched an Amazon Linux t2.micro free tier instance
1. Gave permission to connect on port 8080 to the security group 
1. Downloaded OpenImadis bundle from [here](https://drive.google.com/file/d/0BzfMMaJugSVTbVVpQThVa0t4Y1k/view?usp=sharing). <br>
1. Install  [MySql](http://dev.mysql.com/downloads/). <br>
  ` sudo yum install mysql-server`
  `sudo service mysqld start`
1. Upgrade java to 1.8 <br> `sudo yum install java-1.8.0` <br> `sudo yum remove java-1.7.0-openjdk`
1. Create Databases. <br>
   `mysql -u root -p < $server_bundle/ServerApps/db/mysql_database_schema.sql`
1. Install Tomcat <br>
     `sudo yum install tomcat7`
1. install dos2unix <br>
 `sudo yum install dos2unix`
1. dos2unix $server_bundle/server.properties
1. dos2unix $server_bundle/deploy.sh
1. update server.properties with the directory paths on the server machine.
   1. Create a "storage" folder and point all storage paths to this folder
   1. tomcat path needs to be set to /var/lib/tomcat7/webapps
   1. Add write permissions to the webapps folder.
1. Run deploy.sh. This script will do the following.
   1. Moves iManage webapp in the $server_bundle/WebApps to tomcat/webapps. 
      1. Updates Database related properties in context.xml. <br> ` verify database url, database driver, database username and password`
      1. Creates following directories on the server machine and update the corresponding locations in context.xml. <br> `log_storage, storage_root, movie_storage, image_cache_storage, task_log_storage, backup_storage, export_storage, zoom_storage`
   1. Moves solr webapp in the $server_bundle/WebApps/ to tomcat/webapps. 
      1. Creates a directory to store solr_data. 
      1. Updates solr/home path in solr/WEB-INF/web.xml with the created directory
   1. Extracts cache-deploy in $server_bundle/ServiceApps. Update icache.properties for Logging.
   1.  Extracts worker-deploy in $server_bundle/ServiceApps. Update iworker.properties for Logging, Cache, Service, Solr, Database properties.
1. update "lib\\*" to "lib/*" in both run_cache.sh and run_worker.sh
1. Start cache.<br> `dos2unix icache_proprties.txt` <br> `dos2unix run_cache.sh` <br>
   Run the script `run-cache.sh` in cache-deploy <br> `nohup ./run_cache.sh&`
1. Start tomcat. <br> sudo service tomcat7 start <br>
1. Start worker.<br> `dos2unix iworker_proprties.txt` <br> `dos2unix run_worker.sh` <br>
     Run the script ` run-worker.sh` in worker-deploy. <br> `nohup ./run_worker.sh&`
1. Once the deployment is scuccessful, server should be up at http://localhost:8080/iManage/standard/login.html
1. login as "administrator" using the password present in context.xml.
1. Use the "Administrator" interface to create users and projects as described [here](Getting Started)
1. ` java.lang.ClassNotFoundException: org.apache.tomcat.dbcp.dbcp.BasicDataSourceFactory ` <br> Exception in catalina.out resulted in login failure. copied `tomcat-dbcp.jar to /usr/shar/tomcat7/lib` and restarted tomcat to fix this.
**1.STILL  OPEN: solr failed to load with <br> `SEVERE: java.lang.RuntimeException: Can't find resource 'solrconfig.xml' in classpath or ..`** <br> somehow solr is not able to read solr.xml and hence cannot finf solrconfig.xml. could not figure out why though even after spending a day 👎 .. will come back to this.
**ALL THESE ERRORS WERE DUE TO root RUNNING TOMCAT AND NOT BEING ABLE TO READ USER HOME DIRECTORIES**
Fixed by running a downloaded tomcat from: <br> `wget http://www.us.apache.org/dist/tomcat/tomcat-7/v7.0.78/bin/apache-tomcat-7.0.78.tar.gz` <br> Need to come back to configure this.
1. Created user, team, project using the administrator interface
1. Logged on as a user with upload privileges. Downloaded the acquisition client from download link.
1. Run the acquisition client  `./run-acq.sh` and upload images
1. Images thumbnail loads but images did not load in Image view. This was a problem due to single CPU on the AWS instance. Upgraded to an instance with 2 Cores to solve this problem.
