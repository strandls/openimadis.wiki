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
1. Update the following properties files
  1. iManage
    1. context.xml
  1. solr
    1. WEB-INF/web.xml
    1. specify solr/home
  1. tileviewer
    1. WEB-INF/client.properties 
      1. clientID - Get using iManage Admin interface
      1. cacheDir - Provide the directory path

