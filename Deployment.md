iManage Deployment package can be downloaded from [here](https://github.com/strandls/imaging). This bundle contains the following.

## Depoyment Packages:

### Server
1. WebApps
  1. iManage
  1. solr
  1. tileviewer
1. Server-Apps
  1. cache-deploy
  1. worker-deploy
  1. schema for solr

### Client
1. Desktop Bundle
  1. Upload Client
  1. Upload Service
  1. Client API
    1. jar
    1. javadocs
    1. code-examples
    1. compute-publisher-example

## Deployment Instructions:

Here are the detailed instructions for deployment.

### Server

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

### Desktop