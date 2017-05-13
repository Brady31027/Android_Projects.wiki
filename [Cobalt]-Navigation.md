### Overview

* Cobalt offers a navigation system based on native transitions -- fast
* Allow the web side to push any web page and to choose in which native controller the page will be shown
  * A default fullscreen controller is packed with Cobalt

### Navigation Operations on the Web side

* cobalt.navigate.push
  * to push a new page
* cobalt.navigate.pop
  * to pop the current page
* cobalt.navigate.popTo
  * to pop to a specified previous page
* cobalt.navigate.modal and cobalt.navigate.dismiss
  * for an alternative navigation
* cobalt.navigate.replace
  * to replace the current page with another

#### Cobalt Config
All the above navigation operations rely on the declaration in the cobalt.conf file  
  
For example, navigation operations could be subject to **myVideoController** below or fallback to the default case
<pre>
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
</pre>

