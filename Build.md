# Quick-Start: 

## Instructions to get and build the source code

1. Clone the repository
   
   `git clone https://github.com/strandls/openimadis`

1. If you already have cloned the openimadis repository, pull the updates before building

   `git pull`  

1. Download and install [Tomcat7](https://tomcat.apache.org/download-70.cgi)

1. Download and install [Gradle](https://docs.gradle.org/current/userguide/installation.html) on the system where you need to build.

1. Ensure jdk7 is installed, and _JAVA_HOME_ is set correctly. If there are multiple java on the system the jdk to be used for building can be specified in [Gradle Build Environment (https://docs.gradle.org/current/userguide/build_environment.html). Make sure _CATALINA_HOME_ is set correctly in your Environment. Set it to Tomcat7 bin directory. A sample configuration: 

 `export JAVA_HOME=/cygdrive/c/Program\ Files/Java/jdk1.7.0_79`

 `export JRE_HOME=/cygdrive/c/Program\ Files/Java/jdk1.7.0_79`

 `export PATH=$PATH:/cygdrive/c/openImaDis/gradle-2.14.1/bin`

 `export CATALINA_HOME=C:\\openImaDis\\apache-tomcat-7.0.70\\`

1. Run shell script **_buildServerBundle.sh_** (present in the root directory) to create server bundle.

1. After successful execution of the script, ServerBundle is created in _REPOSITORY_ROOT/build/distributions_

1. Follow instructions [here](https://github.com/strandls/openimadis/wiki/Deployment-QuickStart) to deploy the server.


## Default build uses 5.1.5 version of bioformats. If you wish to use another version of bioformats library

1. Download bio-formats jar you wish to use. 

1. The downloaded bio-formats jar needs to be updated with format readers for openImaDis. A helper script to updated the 
bio-formats jar can be found at _REPOSITORY_ROOT/scripts/loci_tools/**updateLociToolsJar.sh**_

1. Run the script with the path of _loci_tools.jar_ (bio-formats jar) as input.

1. This will update the input _loci_tools.jar_ with the format readers for openImaDis. Kindly make backup of loci_tools.jar if you want to keep the original file for future use.

1. Update the path of _loci_tools.jar_ in dependencies section of _REPOSITORY_ROOT/icore/build.gradle_ with the actual path of the updated _loci_tools.jar_

1. Also, update copyUploadServiceLibs section of _REPOSITORY_ROOT/iclient/build.gradle_ with the actual path of the updated _loci_tools.jar_



 