1. Install  [MySql](http://dev.mysql.com/downloads/) <br>
   sudo apt-get install mysql-server
2. Create Databases <br>
   mysql -u root -p < SOURCE_REPO/imaging/iengine/trunk/db/mysql_database_schema.sql
3. Install Tomcat <br>
   wget http://www.us.apache.org/dist/tomcat/tomcat-7/v7.0.64/bin/apache-tomcat-7.0.64.tar.gz tar -xvzf apache-tomcat-7.0.64.tar.gz
4. Export JAVA_HOME in System Environment <br>
   export JAVA_HOME=<JAVA_HOME_PATH>
5.