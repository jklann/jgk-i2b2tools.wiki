# i2b2 is notoriously difficult to install. 
## Other approaches to mitigate this:

   * The official i2b2 [VMWare Image](https://www.i2b2.org/software/index.html)
   * Kavi Wagholikar's unofficial [Docker Images](https://github.com/waghsk/i2b2-quickstart) or his [automated scripts](https://github.com/waghsk/i2b2-quickstart/wiki/Nondocker-install) that build from source on CentOS.
   * The [Integrated Data Repository Toolkit Install Wizard](https://community.i2b2.org/wiki/display/IDRT/200.+i2b2+Wizard)
      * Installs i2b2 on Linux, tested on Ubuntu. Has not been maintained since 2016.

## Simple Native i2b2 installation 

Happily, it is possible to install the full i2b2 Wildfly stack natively on your machine without building from source, by leveraging pieces of the Docker image. This was tested on 1.7.11.

0. *Prerequisites*: You will need to install the following software. (If you're a developer you might already have these installed.)
   * [ant](https://community.i2b2.org/wiki/display/getstarted/2.4.3+Apache+Ant) 
   * The [Java JDK](https://community.i2b2.org/wiki/display/getstarted/2.4.1+Java+JDK) *(30min)*
   * [Docker](https://download.docker.com/)
   * [git](https://git-scm.com/downloads) 
   * A webserver, like [apache httpd](https://httpd.apache.org/)
1. Install [Wildfly](https://wildfly.org/downloads/) (I installed 14.01.) *(30min)*
2. Install i2b2-server-common *(30 min)*
   1. Clone the [i2b2 github repository](https://github.com/i2b2/i2b2-core-server.git).
   2. [Set the Wildfly install directory](https://community.i2b2.org/wiki/display/getstarted/4.4.1+Configure+the+Server-common+Build+Properties)
   3. Run the [deploy script](https://community.i2b2.org/wiki/display/getstarted/4.5+Deployment).
4. Obtain i2b2.war, configuration, and datasource files. These instructions show how to retrieve these from the Docker images. This version will be configured for a local postgres database. *(45min)*
   1. `docker run -d --name i2b2-wildfly-test i2b2/i2b2-wildfly`
   2. `docker cp i2b2-wildfly-test:/opt/jboss/wildfly/standalone/deployments/i2b2.war /opt/wildfly-14.0.1.Final/standalone/deployments/i2b2.war` (Modify as needed for your target path)
   3. Copy datasource files (wildcard copying is not possible, you need to do one at a time)
      1. `docker cp i2b2-wildfly-test:/opt/jboss/wildfly/standalone/deployments/crc-ds.xml opt/wildfly-14.0.1.Final/standalone/deployments/`
      2. `docker cp i2b2-wildfly-test:/opt/jboss/wildfly/standalone/deployments/im-ds.xml opt/wildfly-14.0.1.Final/standalone/deployments/`
      3. `docker cp i2b2-wildfly-test:/opt/jboss/wildfly/standalone/deployments/ont-ds.xml opt/wildfly-14.0.1.Final/standalone/deployments/`
      4. `docker cp i2b2-wildfly-test:/opt/jboss/wildfly/standalone/deployments/pm-ds.xml opt/wildfly-14.0.1.Final/standalone/deployments/`
      5. `docker cp i2b2-wildfly-test:/opt/jboss/wildfly/standalone/deployments/work-ds.xml opt/wildfly-14.0.1.Final/standalone/deployments/`
      6. You will also need to modify all the lines with a docker container name (i.e. `i2b2-pg`) to `localhost` in all the above files.
   4. Copy the configuration files
      1. `docker cp i2b2-wildfly-test:/opt/jboss/wildfly/standalone/configuration/crcapp opt/wildfly-14.0.1.Final/standalone/configuration/crcapp`
      2. `docker cp i2b2-wildfly-test:/opt/jboss/wildfly/standalone/configuration/ontologyapp opt/wildfly-14.0.1.Final/standalone/configuration/ontologyapp`
      3. `docker cp i2b2-wildfly-test:/opt/jboss/wildfly/standalone/configuration/workplaceapp opt/wildfly-14.0.1.Final/standalone/configuration/workplaceapp` 
5. Add the dodeploy file: `touch opt/wildfly-14.0.1.Final/standalone/deployments/i2b2.war.dodeploy` *(0min)*
6. Obtain the database. You will either need to step through the [Data Installation guide](https://community.i2b2.org/wiki/display/getstarted/Chapter+3.+Data+Installation) to install locally, or you can use the docker postgres image: *(10min)*
   * `docker run -d -p5432:5432 --name i2b2-pg i2b2/i2b2-pg`
7. Obtain the webclient. *(15min)*
   * Set up a webserver like Apache if you don't have one already. 
   * From your web root: `git clone https://github.com/i2b2/i2b2-webclient.git`
   * Edit `i2b2-config-data.js` as per the [webclient install guide](https://community.i2b2.org/wiki/display/getstarted/7.4+Configuration)
6. Start Wildfly: `/opt/wildfly-14.0.1.Final/bin/standalone.sh` You're done! You should be able to login via the webclient.
      

## NOTES:

* The docker image does not include the [FR cell](https://community.i2b2.org/wiki/display/getstarted/Chapter+12.+File+Repository+%28FR%29+Cell+Install) or the IM cell. These will need to be built separately if needed.
* Information in the install guide on [turning on server debug messages](https://community.i2b2.org/wiki/display/getstarted/2.4.2.2+Wildfly+Logging+Configuration) appears to be incorrect. Instead, if you want the (very verbose) debug logging, you will need to add `log4j.logger.edu.harvard.i2b2=DEBUG` to `/opt/wildfly-14.0.1.Final/standalone/deployments/i2b2.war/WEB-INF/classes/log4j.properties`

