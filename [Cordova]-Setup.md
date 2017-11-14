### Prerequisites
* Download and install [Node.js](https://nodejs.org/)
  * Open Terminal to check whether the npm command is supported
* Install Cordova via the command: **$sudo npm install -g cordova**

### Create a New Project
* cd to the folder in which you want to put your project
  * $cordova create easyLife easylife.ojsb.com easyLife
    * easyLife: project name
    * easylife.ojsb.com: package name
    * eastLife: app title
* create supported platforms
  * $cordova platforms add android
    * easyLife/platforms/android/ will be created
* Build project
  * $cordova build
  
### Integrate Cordova into Android Studio
* Open Android Studio and import project from /proj_root/platforms/android/
* Source code on-the-fly editing
  * Build > Make Project
* Result
  * ![screencap](https://github.com/Brady31027/Android_Projects/blob/master/cordova/easylife/screencap/cordova_android.png)