1. Download the bundle from here. <br>
   `https://drive.google.com/a/strandls.com/file/d/0ByOwT7GPIoZeMm5SVGxOZHZVbDg/view?usp=sharing`
1. Install  [MySql](http://dev.mysql.com/downloads/). <br>
  ` sudo apt-get install mysql-server`
1. Create Databases. <br>
   `mysql -u root -p < SOURCE_REPO/imaging/iengine/trunk/db/mysql_database_schema.sql`
1. Install Tomcat. <br>
   `wget http://www.us.apache.org/dist/tomcat/tomcat-7/v7.0.64/bin/apache-tomcat-7.0.65.tar.gz` <br>
     `tar -xvzf apache-tomcat-7.0.65.tar.gz`
1. Export JAVA_HOME in System Environment. <br>
   `export JAVA_HOME=JAVA_HOME_PATH`
1. Move iManage in the bundle/WebApps to tomcat/webapps. 
  1. Update Database related properties in context.xml. <br> ` verify database url, database driver, database username and password`
  1. Create following directories somewhere on the server machine and update the corresponding locations in context.xml. <br> `log_storage, storage_root, movie_storage, image_cache_storage, task_log_storage, backup_storage, export_storage, zoom_storage`
1. Move solr in the bundle to tomcat/webapps. 
  1. Create a directory to store solr_data. 
  1. Update solr/home path in solr/WEB-INF/web.xml with the created directory
1. Extract cache-deploy in ServiceApps from the bundle. Update icache.properties for Logging.
1. Extract worker-deploy in ServiceApps from the bundle. Update iworker.properties for Logging, Cache, Service, Solr, Database properties.
1. Start cache.<br>
   Run the script ` run-cache.sh` in cache-deploy
10. Start tomcat. <br> Run the script startup.sh in tomcat/bin
11. Start worker.<br>
     Run the script ` run-worker.sh` in worker-deploy
