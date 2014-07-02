iDrop Lite is a Java applet that allows bulk upload and download of files from iRODS, meant to be integrated into web interfaces.  It's much faster, as it's a direct connection to iRODS, and can do recursive uploads as well as parallel transfers.

iDrop runs in several forms.  It can be:
* a bulk upload tool that allows selections of local files to transfer to iRODS
* a bulk download tool that uses a 'shopping cart' abstraction to download a list of files
* a two-pane, local and iRODS tree transfer client

These modes are selected by the applet tag you are passing to iDrop Lite.  iDrop is integrated into your page by including an applet tag in your web page that is dynamically generated.  This tag contains a mode selection, information to set relevant directories, as well as login information.  The login is seamless as it uses a one time temporary password that is passed to the applet.

## Using applet for bulk upload





