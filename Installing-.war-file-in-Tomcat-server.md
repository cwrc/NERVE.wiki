***See the included Dockerfile for a build example, the following is obsolete.***

These instructions assume you have a functioning Tomcat server.  The .war file is pre-compiled and can be found in the git repository at **'/NerveServer/dist/NerveService.war'**.

**1a) Checkout repository**<br>
git clone git@github.com:cwrc/NERVE.git (with key)<br>
git clone git://github.com/cwrc/NERVE.git (without key)<br>

**1b) Download the war file**<br>
wget https://github.com/cwrc/NERVE/raw/master/dist/NerveService.war

**2) Deploy by copying archive file**<br>
Copy the .war file /NERVE/dist/NerveService.war to the $CATALINA_HOME\webapps directory of any Tomcat instance. If the instance is running, the deployment will start instantly as Tomcat unpacks the archive and configures its context path.

**3) Access web service**<br>
The web service will now be located at http://yourserver.com/NERVESERVER/, which will be the root address for the endpoints.

**4) Test deployment**<br>
Brows to http://yourserver.com/NERVESERVER/test.html and click on "Run Functional Tests" to test the deployment.  Note code coverage will only work if the server has been set up with the jacoco agent.
