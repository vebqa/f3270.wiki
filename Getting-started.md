Clone repository
+ clone repository
+ import as maven project

Build with maven
+ mvn clean install (skip tests)

Download s3270 client
+ download the latest stable version of x3270 from their project page: http://x3270.bgp.nu

Install a test system
+ install the music sp demo system from this location: http://www.canpub.com/teammpg/de/sim390/
+ configure your music sp system
+ set the gui server port in to 23: remote3270port 23

![](https://github.com/vebqa/f3270/blob/master/doc/musicsp.png)

Start testing...
+ create junit launch configuration for MusicTest
`
-Dhost.client.path=C:\\Tools\\wc3270-3.6ga5-noinstall-32\\ws3270.exe
-Dhost.app.user=$000
-Dhost.app.password=music`