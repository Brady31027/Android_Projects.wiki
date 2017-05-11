### Overview
Cobalt is a hybrid (native + web) framework for mobile apps

### View
Similar to native Android apps, an activity may contain more than one views. However, Cobalt apps implement views using HTML. In other words, a Cobalt application is a set of HTML pages which are embedded into a native Android project. Usually, each view is defined in a separate HTML file/page. -- Why? Because once you define all the views in a single HTML page/file, all these views will be put to a single native container such as WebView, in this case, the view transitions may rely on Javascript or CSS animations, and the performance could be probably suck as fuck.
  
### Native Navigation between Views
As mentioned in the previous section, Cobalt defines every view in a separate HTML page, we must have native containers (WebViews) to hold and display these views. Therefore, the transitions between views is native. We just manipulate directly to the WebViews. -- No Javascript or CSS animation.
  
### Brief Summary
Web-based view contents and Native-based view transitions
![Native v. Cordova v. Cobalt](https://raw.githubusercontent.com/wiki/cobaltians/cobalt/pictures/fullNative_vs_Cordova_vs_Cobalt.png)

*** 

### More Advanced Features
#### Customized Controller
Each view can be customized with native components or options. Simply setup these views in the **cobalt.conf** file using JSON.  
* Example
```json
{
    "controllers": {
        "default": {
            "ios": "ViewController",
            "iosNib": "ViewControllerNib",
            "android": ".MyActivity",
            "pullToRefresh" : true
        },
        "myVideoController": {
            "ios": "MyVideoViewController",
            "android": "com.example.myApplication.MyVideoActivity"
        }
    }
}
```
Explanation:  
Each view, named here "controller" is defined by a few keys: 
* default key: Use if a cobalt.navigate('push/modal') is made without specifying a controller name, or when the specified controller is not found. 
* ios (mandatory for iOS apps): The name of the class to use
* iosNib (optional for iOS apps): The name of the .xib file to use with the class name defined in ios'
* android (mandatory for Android apps): The name of the class to use. 
  * Can set the full package name like com.example.myApp.myActivity or use the . shortcut to start from your app package.
* pullToRefresh (optional): If set to true, a pullToRefresh is added to the webview.
* infiniteScroll (optional) : If set to true, a infiniteScroll is added to the webview. 
  
Use Plugins is another way to customize the Controller  
  
Each plugin must be defined in the plugins array of cobalt.conf. Each plugin is represented by an object whose key is used as the plugin identifier in plugin exchanges between web and native, and contains classes names that will be instantiated by the Cobalt plugins system for each platform.  
```json
{
    "controllers": {
         ...
    },
    "plugins": {
        "myPluginName": {
            "ios": "MyPluginClass",
            "android": "com.example.MyPluginProject.MyPluginClass"
        },
        ...
    }
}
```
If a plugin is not linked to the project, Cobalt plugin manager is built in a way that it doesn't block the project compilation.

#### Web UI
NO SUCH THINGS! Cobalt is not a UI framework. Cobalt is a tool to display web pages, navigate between them and organize the exchanges between the native side and the web content. -- Try ionics or EmberJs.

#### Flexible Development
* Full Web
  * You can create a Cobalt app with 100% of web code and writing 0 lines of native code!
* Only a few Web
  * You can create a native app and use Cobalt for a single page, or two.
* Web hidden in background
  * You can use Cobalt as a background helper for some web tasks, like some WebRTC stuff
  * The Cobalt WebView doesn't need to be shown on screen to work.
* Mixed views
  * You can create hybrid views with, for example, a native video player and a list of tracks in a Cobalt WebView.
  * You can also have multiple webviews on screen. Have them in a horizontal swiping system and so on.
* No PHP
  * Display content as HTML from your data
  * Dynamic data can be generated and bound by using HandlebarsJS, EmberJS or AngularJS
* Storage
  * Cobalt provide an enhanced localStorage and a WebServices plugin to store your data offline, filter them, and so forth.

