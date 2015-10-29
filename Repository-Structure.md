# Repository Structure

## Java Modules - jars

* core modules
 * icore
 * iengine
* server module
 * iserver
* client module
 * iclient
* acquisition client
 * ithreedview
 * iviewer
 * iacquisition
* worker module
 * iworker
* compute module
 * icompute

## Resources - jars
* luts
* messages
 * errormessages
 * notificationmessages
 * historymessages
* icons
* daoxmls

## Webapps - wars
* tileviewer
* imanagewebapp
* solr

# Build Targets  (gradle projects)

## bundles - zips
* acquisition-bundle
 * acquisition client
 * client jar
 * upload service
 * publisher/compute-bundle
* server-bundle
 * imanagewebapp
 * solr
 * tileviewer
 * cache
 * worker
 * compute
 * configs
  * database-setup
  * solr-config
  * imanagewebapp-config
  * cache-config
  * worker-config
  
## deployment - scripts
* server-deployment
* client-deployment

## updates - scripts
* server-update
* client-update

## thirdparty plugins - zip
* imagej-plugin
* icy-plugin

## compute plugins - zip
* sample-compute
