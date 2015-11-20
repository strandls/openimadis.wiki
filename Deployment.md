iManage Deployment package can be downloaded from [here](https://github.com/strandls/imaging). This bundle contains the following.

* WebApps
 * iManage
 * solr
 * tileviewer
* Server-Apps
 * cache-deploy
 * worker-deploy
 * schema for solr
* Desktop Bundle
 * Upload Client
 * Upload Service
 * Client API
  * jar
  * javadocs
  * code-examples
  * compute-publisher-example

 Here are the detailed instructions to deploy this.

 1. Copy the webapps to tomcat 7. Tomcat 7 can be downloaded from here
 2. Update the following properties files
  * iManage
   * context.xml
  * solr
   * WEB-INF/web.xml
    * specify solr/home
  * tileviewer
   * WEB-INF/client.properties 
    * clientID - Get using iManage Admin interface
    * cacheDir - Provide the directory path

