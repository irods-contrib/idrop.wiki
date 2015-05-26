iDrop Web allows web browser access to iRODS grids. This is a simple .war file that may be deployed on any commodity servlet container such as Tomcat.

## Install 

### Step 1 - Download and install .war

A pre-compiled war file is available [here] (https://code.renci.org/gf/download/frsrelease/221/2508/idrop-web2.war).  Select iDrop Installers and look for the idrop-web2.war file.  Download it and install it on Tomcat or other container.


### Step 2 - Configure the app

iDrop web will look in /etc/idrop-web/ for an idrop-web-config2.groovy file.  Here you can configure the URL that will be used to access the app, as well as login presets of host, zone, port if desired.  A template for this configuration file is available [here] (https://github.com/DICE-UNC/idrop/blob/master/idrop-web/idrop-web-config2.groovy)

The key thing is to set the production host url, like this:

 production {  grails.serverURL = "http://my.host.name/idrop-web2" } 

Really this value is used to create links within your page, so just make sure it matches the URL where your web app is deployed, including if you put Apache HTTP server or SSL in front of it, otherwise your links will be messed up.  

These values are picked up when Tomcat starts, so you may need to stop and start Tomcat to pick up a value that is changed.  Also make sure the user that is running Tomcat can see this config.  There's no secure info in the config like passwords, it's just options.

Download the idrop-web-config2.groovy file from [here](https://github.com/DICE-UNC/idrop/blob/master/idrop-web/idrop-web-config2.groovy).  Copy this text into an /etc/idrop-web/idrop-web-config2.groovy file on your server where Tomcat, or some other container, is running.


