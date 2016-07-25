## Instructions to get and build the source code

1. If you do not already have the openimadis repository, clone the repository
   
   `git clone https://github.com/strandls/openimadis`

1. If you already have cloned the openimadis repository, you might want to pull the updates before building

   `git pull`  

1. [Install Tomcat7](https://tomcat.apache.org/download-70.cgi), if not already installed.

1. Make sure _CATALINA_HOME_ is set correctly in your Environment

1. [Install Gradle](https://docs.gradle.org/current/userguide/installation.html) on the system where you need to build, if not already installed.

1. Make sure jdk7 is installed, and _JAVA_HOME_ is set correctly. If there are multiple java on the system the jdk to be used for building can be specified in [Gradle Build Environment](https://docs.gradle.org/current/userguide/build_environment.html).

1. Run shell script **_buildServerBundle.sh_** (present in the root directory) to create server bundle.

1. After successful execution of the script, ServerBundle is created in _REPOSITORY_ROOT/build/distributions_

1. Follow instructions [here](https://github.com/strandls/openimadis/wiki/Deployment) to deploy the server.

## If you wish to use another version of bioformats library

1. Download bio-formats jar you wish to use. 

1. The downloaded bio-formats jar needs to be updated with format readers for openImaDis. A helper script to updated the 
bio-formats jar can be found at _REPOSITORY_ROOT/scripts/loci_tools/**updateLociToolsJar.sh**_

1. Run the script with the path of _loci_tools.jar_ (bio-formats jar) as input.

1. This will update the input _loci_tools.jar_ with the format readers for openImaDis. Kindly make backup of loci_tools.jar if you want to keep the original file for future use.

1. Update the path of _loci_tools.jar_ in dependencies section of _REPOSITORY_ROOT/icore/build.gradle_ with the actual path of the updated _loci_tools.jar_

1. Also, update copyUploadServiceLibs section of _REPOSITORY_ROOT/iclient/build.gradle_ with the actual path of the updated _loci_tools.jar_



 