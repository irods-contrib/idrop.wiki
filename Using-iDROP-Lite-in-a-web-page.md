iDrop Lite is a Java applet that allows bulk upload and download of files from iRODS, meant to be integrated into web interfaces.  It's much faster, as it's a direct connection to iRODS, and can do recursive uploads as well as parallel transfers.

iDrop runs in several forms.  It can be:
* a bulk upload tool that allows selections of local files to transfer to iRODS
* a bulk download tool that uses a 'shopping cart' abstraction to download a list of files
* a two-pane, local and iRODS tree transfer client

These modes are selected by the applet tag you are passing to iDrop Lite.  iDrop is integrated into your page by including an applet tag in your web page that is dynamically generated.  This tag contains a mode selection, information to set relevant directories, as well as login information.  The login is seamless as it uses a one time temporary password that is passed to the applet.

## Using applet for bulk upload

Bulk upload mode will position iDrop lite in a provided target iRODS directory, with the option to change it.  This will allow selection of multiple local files and directories to be uploaded to iRODS.  The sample applet tag would look like so:

```XML

<div id="appletTagDiv">
<applet code="org.irods.jargon.idrop.lite.iDropLiteApplet" codebase="https://code.renci.org/gf/download/frsrelease/217/2371" archive="idrop-lite-2.0.1-SNAPSHOT-jar-with-dependencies.jar" width="800" height="600"><param name="mode" value="2">
<param name="host" value="fedZone1">
<param name="port" value="1247">
<param name="zone" value="fedZone1">
<param name="user" value="test1">
<param name="password" value="ede25580426dad41d82ebb17eefce005">
<param name="absPath" value="/fedZone1/home/test1/jcr">
<param name="uploadDest" value="/fedZone1/home/test1/jcr">
<param name="defaultStorageResource" value="">
<param name="displayMode" value="2">
</applet>
</div>

```



Note the displayMode value that causes the applet to configure itself in bulk upload mode.  Note as well the absPath value that sets the default iRODS directory for the upload action.


## Using applet for bulk download

In bulk download mode, a shopping cart abstraction is utilized.  The main idea is to allow a web interface to build a shopping cart function, stored in HTTPSession as a simple list of selected iRODS paths.  Upon checkout, in the web tier, this stored cart is serialized into an iRODS file in a special 'dot' collection.  There is a jargon library available that can help with the cart serialization.

After the cart is built (covered below) one may invoke iDrop lite with the following tag.  The cart itself is stored in iRODS, and the location of the cart is passed to the applet.  The applet finds the cart data and gets a list of paths, and will download those selected files and collections to a selected local directory.

```XML

<applet code="org.irods.jargon.idrop.lite.iDropLiteApplet" codebase="https://code.renci.org/gf/download/frsrelease/217/2371" archive="idrop-lite-2.0.1-SNAPSHOT-jar-with-dependencies.jar" width="800" height="600">
<param name="mode" value="2">
<param name="host" value="fedZone1">
<param name="port" value="1247">
<param name="zone" value="fedZone1"><param name="user" value="test1">
<param name="password" value="a408b69a4749e4a5171694257eeeaf79">
<param name="absPath" value="">
<param name="uploadDest" value="">
<param name="defaultStorageResource" value="">
<param name="key" value="1404311483449">
<param name="displayMode" value="3">
</applet>


```

Note the displayMode value of 3 for shopping cart mode as well as the 'key' which is provided by the Jargon supporting library when the shopping cart is serialized.

### Serializing the shopping cart in Jargon

Support for the shopping cart is found in the Jargon-core libraries in the jargon-data-utils subpackage.  Here is the shopping cart service: [(code)](https://github.com/DICE-UNC/jargon/blob/master/jargon-data-utils/src/main/java/org/irods/jargon/datautils/shoppingcart/ShoppingCartService.java)