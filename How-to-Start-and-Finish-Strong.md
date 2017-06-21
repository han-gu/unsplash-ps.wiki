## ### Here's a quick tutorial on how to start and publish your project as quickly as possible so you can focus on the actual coding!

### Starting:
* Follow the tutorial here to start a new extension with Sublime: https://github.com/davidderaedt/CC-Extension-Builder-for-Sublime-Text
* In the manifest.xml file there are a few lines you should pay attention to:
    * Hostlist Version: If you’re running CC, then 15.0 will do
    * Resources: Copy paste the three lines of code in my manifest.xml starting with "CEFCommandLine" if you wish to use node in your project. Otherwise, node is automatically disabled.
* From there, just start coding like it’s a regular website!
* If you want to do remote debugging, copy my .debug file and open up localhost:8088 (or whichever port you choose) when the app is running on Photoshop to look at errors from console

### Publishing:
* First you have to sign your project, Go here and download CC extensions signing toolkit: http://labs.adobe.com/downloads/extensionbuilder3.html
* Open up terminal and cd into your project folder
* Then type: ./ZXPSignCmd -sign <path to project folder> <myExtension.zxp> <MyCert.p12> <abc123>
* Upload the resulting zxp file with the “upload single file” option when publishing a new product on Adobe Exchange