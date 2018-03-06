# Clone repository
+ clone repository
+ import as maven project

# Build with maven
+ mvn clean install (skip tests)

# Download s3270 client
+ download the latest stable version of x3270 from their project page: http://x3270.bgp.nu
+ extract the files somewhere on your local disk
+ tested with versions 3.5 & 3.6

# Install a test system
+ install the music sp demo system from this location: http://www.canpub.com/teammpg/de/sim390/
+ configure your music sp system
+ set the gui server port in to 23: remote3270port 23
+ start the music system.
![](https://github.com/vebqa/f3270/blob/master/doc/musicsp_console.png)
+ check that the remote 3270 listene is installed on port 23
![](https://github.com/vebqa/f3270/blob/master/doc/musicsp.png)
+ you can start a terminal with File=>Add a local 3270 session=>> Select a model


# Start testing...
+ create junit launch configuration for MusicTest
+ point the client path to your local s3270.exe file:
`-Dhost.client.path=pathTo\\ws3270.exe`
+ the standard user for a local music system (see: music documentation):
`-Dhost.app.user=$000`
+ the standard user password for a local music system (see: music documentation):
`-Dhost.app.password=music`
+ run the junit
+ the log should start like this:
![](https://github.com/vebqa/f3270/blob/master/doc/MusicTest_console.png)