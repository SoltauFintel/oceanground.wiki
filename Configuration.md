# AppConfig.properties

You must set "port", "host" and "webhost".

You must set "IdOfAllowedUser" and the facebook values if "auth" is not false.

You should set "imagePrefix".

You should set "dbhost", "dbuser" and "dbpw" if you want to use a secure database.

## port
Container Port. This is the port the program listens inside the container. Usually 9032 is used.

## development
Must be false in production.

## imagePrefix
Example: localhost:5000/

If the user enters only the container name the image name will be created using this image prefix and the container name. It should be the host name and usually the host port of the server that hosts the Docker registry - plus "/".

## standardImageAuthor
This is the author name used for your Docker images. If you fill this your images will be listed at the top.

## webhost
This is the web host name (or IP address) without protocol and without port number for calling the ping and the info resources of containers.

## restfolder
Default: "/rest/"

The ping resource will be build using "http://" + webhost + ":" + port number + restfolder + "ping". Same for the info resource but with "info" at the end.

## restfolder2
Default: "/rest/_"

Alternative value for restfolder. If the resource is not accessible with restfolder OceanGround tries restfolder2.

## auth
Set it to false if you run OceanGround on your local computer. Set it to true if you run OceanGround in the web.

## IdOfAllowedUser
It is "Facebook#" plus your Facebook user id.
This value is not needed if the auth option was set to false.

How to get your Facebook user id? Just enter any value (e.g. "Facebook#0") and try to log in. In the error console you can see your real user id.

## Facebook values
see German [Maja documentation](https://github.com/SoltauFintel/maja-web/wiki/Maja-framework_de)

You don't need these values if you set auth to false.

You need values for the keys "facebook.key" and "facebook.state" from the Facebook Developer Center.
You also need "facebook.secret" and "facebook.url".

### facebook.secret
any value

### facebook.url
The value must be "https://graph.facebook.com/v2.9/me".

## dbhost
Default: localhost

The host name [and the port] of the server that contains the MongoDB database.

## host
Protocol + web host name (or IP address) [+ host port number] of the container. It is needed for the Login callback. The oceangroundupdater Container has got another port number.

## dbname
Default: oceanground

The database name. MongoDB version 3.2.6 was used for development.

OceanGround creates collections with the names "Container" and "KnownUser".

## dbuser
The MongoDB user name. Don't use this option if no user login is needed.

## dbpw
The readable password for the MongoDB user. Don't use this option if no user password is needed.
