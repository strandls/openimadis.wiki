1. Download the bundle from here. <br>
   `https://drive.google.com/a/strandls.com/file/d/0ByOwT7GPIoZeMm5SVGxOZHZVbDg/view?usp=sharing`
1. Install  [MySql](http://dev.mysql.com/downloads/). <br>
  ` sudo apt-get install mysql-server`
2. Create Databases. <br>
   `mysql -u root -p < SOURCE_REPO/imaging/iengine/trunk/db/mysql_database_schema.sql`
3. Install Tomcat. <br>
   `wget http://www.us.apache.org/dist/tomcat/tomcat-7/v7.0.64/bin/apache-tomcat-7.0.65.tar.gz` <br>
     `tar -xvzf apache-tomcat-7.0.65.tar.gz`
4. Export JAVA_HOME in System Environment. <br>
   `export JAVA_HOME=JAVA_HOME_PATH`
5. Create following directories somewhere on the server machine and update the corresponding locations in context.xml.
`log_storage, storage_root, movie_storage, image_cache_storage, task_log_storage, backup_storage, export_storage, zoom_storage`
6. Move solr in the bundle to tomcat/webapps.
7. Update Database related properties in context.xml.
` verify database url, database driver, database username and password`
8. Update icache.properties for Logging.
8. Update iworker.properties for Logging, Cache, Service, Solr, Database properties.
9. Start cache.<br>
   Extract cache-deploy in ServiceApps from the bundle. Run the script ` run-cache.sh`.
10. Start tomcat.
11. Start worker.<br>
    Extract worker-deploy in ServiceApps from the bundle. Run the script ` run-worker.sh`.
