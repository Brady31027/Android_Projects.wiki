### Overview

* Cobalt offers a navigation system based on native transitions -- fast
* Allow the web side to push any web page and to choose in which native controller the page will be shown
  * A default fullscreen controller is packed with Cobalt

### Navigation Operations on the Web side

* cobalt.navigate.push
  * To push a new page
  * Create a new page and push it in front of the user
  * On Android, a new Activity is started
  * Signature
  * <pre>
      cobalt.navigate.push(Params)
    </pre>
    * Params
      * page (mandatory): The HTML page you want to load from the root web folder
      * controller (optional): The name of the view you want to load, defined in the cobalt.conf
      * data (optional): Data to send to the next page. The next page will receive this data in the onPageShown event
      * animated (optional): Define if the page transition should be animated or not. Default to true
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

