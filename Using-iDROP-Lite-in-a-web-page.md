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

Support for the shopping cart is found in the Jargon-core libraries in the jargon-data-utils subpackage.  Here is the shopping cart service: [code](https://github.com/DICE-UNC/jargon/blob/master/jargon-data-utils/src/main/java/org/irods/jargon/datautils/shoppingcart/ShoppingCartService.java)


The particular method in ShoppingCartService is as follows:

```Java

/**
	 * Place the shopping cart as a serialized file in the given user's home
	 * directory and return a temporary password for that specified user that
	 * may be passed to iDrop lite as the password parameter, or used in another
	 * client.
	 * <p/>
	 * This method may only be called by a rodsadmin user, as it needs to
	 * generate a temporary password. This functionality was added after iRODS
	 * 3.0, and will cause an error if used on a prior iRODS version.
	 * 
	 * @param fileShoppingCart
	 *            {@link FileShoppingCart} representing the file cart data to
	 *            persist
	 * @param key
	 *            <code>String</code> that will be used to serialize the
	 *            shopping cart. Without the correct key, the cart cannot be
	 *            found or de-serialized. This is just an arbitrary shared key
	 *            value.
	 * @param userName
	 *            <code>String</code> with the name of the user for whom the
	 *            cart will be serialized.
	 * @return <code>String</code> with the temporary password that may be used
	 *         to access the cart for the given user and key.
	 * @throws JargonException
	 */
	String serializeShoppingCartAsSpecifiedUser(
			FileShoppingCart fileShoppingCart, String key, String userName)
			throws JargonException;




```


Note that the FileShoppingCart is the Java POJO that should be maintained in your HTTP session.  The 'key' is any random string you wish to provide, and the userName is the user for which the cart will be created.  This puts a file encrypted by that simple key in a 'dot' file in the user home directory for retrieval by the applet, which uses a complementary method in ShoppingCartService to turn the file contents back into a FileShoppingCart object.

An example in iDrop web of the serialization process may be found in the IdropLiteController as shown in this [code](https://github.com/DICE-UNC/idrop/blob/master/idrop-web/grails-app/controllers/org/irods/mydrop/controller/IdropLiteController.groovy).  Specifically, the FileShoppingCart stored in the HTTP Session is serialized like this:

```Java

ShoppingCartService shoppingCartService = new ShoppingCartServiceImpl(
				irodsAccessObjectFactory, irodsAccount,
				dataCacheServiceFactory)
		log.info("getting shopping cart from session")
		FileShoppingCart fileShoppingCart = shoppingCartSessionService.getCartFromSession()
		log.info("shopping cart:${fileShoppingCart}")
		String key = ""
		if (fileShoppingCart) {
			key = String.valueOf(System.currentTimeMillis())
			log.info("key:${key}")
			String shoppingCartFile = ""

			try {
				shoppingCartFile = shoppingCartService.serializeShoppingCartAsLoggedInUser(fileShoppingCart, key)
			} catch (Exception e) {
				if (e.message.indexOf("error creating") > -1) {
					log.error "no default resource found for copy operation"
					def message = message(code:"message.no.resource")
					response.sendError(500,message)
					return
				} else {
					log.error "error serializing shopping cart"
					def message = message(e.message)
					response.sendError(500,e.message)
					return
					}
			}
			log.info("cart serialized to file:${shoppingCartFile}")
		}







```

Note that this method saves the shopping cart given the key you provide. You can then pass that as the 'key' parameter of the applet tag.  You then need to generate the temp user id and password for the user to add them to the applet tag.  In iDrop web we do this and create some JSON that is turned into an applet tag via JavaScript:


```Java
UserAO userAO = irodsAccessObjectFactory.getUserAO(irodsAccount)
		def password = userAO.getTemporaryPasswordForConnectedUser()

		String scheme = request.scheme
		String serverName = request.serverName
		int serverPort = request.serverPort
		String contextPath =request.contextPath

		// Reconstruct original requesting URL
		//String appletUrl = scheme+"://"+serverName+":"+serverPort+contextPath + "/applet"
		//String appletUrl = "http://iren-web.renci.org/idrop-web/applet"

		/* set applet operation mode=2 to indicate temporary password is being sent */
		def mode = "2"

		log.info "temporary user password is: ${password}"
		IdropLite idropLite = new IdropLite()
		idropLite.appletUrl = appletUrl
		idropLite.appletCode = "org.irods.jargon.idrop.lite.iDropLiteApplet"
		idropLite.archive = iDropLiteJar
		idropLite.mode = mode
		idropLite.host = irodsAccount.host
		idropLite.port = irodsAccount.port
		idropLite.zone = irodsAccount.zone
		idropLite.user = irodsAccount.userName
		idropLite.password = password
		idropLite.defaultStorageResource = irodsAccount.defaultStorageResource
		idropLite.absolutePath = ""
		idropLite.key = key

		def jsonResult = ["appletUrl" : idropLite.appletUrl, "appletCode": idropLite.appletCode, "archive": idropLite.archive, "mode":idropLite.mode,
					"host":idropLite.host, "port":idropLite.port, "zone":idropLite.zone, "user":idropLite.user, "password":idropLite.password, "defaultStorageResource":idropLite.defaultStorageResource,
					"absolutePath":idropLite.absolutePath, "key":key]

		render jsonResult as JSON







```
