1. If you do not already have the imanage repository, clone the repository
   
   `git clone [url]`

1. If you already have cloned the imanage repository, you might want to pull the updates before building

   `git pull`  

1. [Install Tomcat7](https://tomcat.apache.org/download-70.cgi), if not already installed.
1. Make sure CATALINA_HOME is set correctly in your Environment

1. [Install Gradle](https://docs.gradle.org/current/userguide/installation.html) on the system where you need to build, if not already installed.

1. Make sure jdk7 is installed, and JAVA_HOME is set correctly. If there are multiple java on the system the jdk to be used for building can be specified in [Gradle Build Environment](https://docs.gradle.org/current/userguide/build_environment.html).

1. Run shell script buildServerBundle.sh (present in the root directory) to create server bundle.

1. After successful execution of the script, ServerBundle is created in REPOSITORY_ROOT/build/distributions




 