### Overview

* Cobalt offers a navigation system based on native transitions -- fast
* Allow the web side to push any web page and to choose in which native controller the page will be shown
  * A default fullscreen controller is packed with Cobalt

### Navigation Operations on the Web side

* cobalt.navigate.**push**  
  ![figure](https://github.com/cobaltians/cobalt/wiki/pictures/push.png)
  * To push a new page
  * Create a new page and push it in front of the user
  * On Android, a new Activity is started
  * Signature
  * <pre>
      cobalt.navigate.push(Params)
    </pre>
    * Params
      * page (**mandatory**)
        * The HTML page you want to load from the root web folder
      * controller (optional)
        * The name of the view you want to load
        * Defined in the cobalt.conf
      * data (optional)
        * Data to send to the next page
        * The next page will receive this data in the onPageShown event
      * animated (optional)
        * Define if the page transition should be animated or not
        * Default value is set to true
  * Example
  * ```javascript
    //push next.html in a default controller
    cobalt.navigate.push({ page : "next.html" });

    //push next.html in MyCustomControllerName controller with no animation.
    cobalt.navigate.push({ page : "next.html", controller:"myController", animated:false });

    //push next.html and send it a data object
    cobalt.navigate.push({ page : "next.html", data :{ hip : "hop" }})
    ```
* cobalt.navigate.**pop**  
  ![figure](https://github.com/cobaltians/cobalt/wiki/pictures/pop.png)
  * To pop the current page
  * Current view will be closed and Cobalt comes back to the latest page in the current navigation
  * On Android, the current activity will be closed
  * Signature
  * <pre>
      cobalt.navigate.pop(Param)
    </pre>
    * Param:
      * data (optional)
        * Data to send back to the previous page
        * The previous page will receive this data in the onPageShown event
  * Example
  * ```javascript
    //pop the current page
    cobalt.navigate.pop();
    ```
* cobalt.navigate.**popTo**
  * To pop to a specified previous page
  * Basically the same as pop()
  * Take the same params as push()
  * Signature
  * <pre>
      cobalt.navigate.popTo(Params)
    </pre>
    * Params:
      * page (**mandatory**)
        * The html page you want to load  
      * controller (optional)
        * The controller you want to use
        * This view should be defined in the cobalt.conf file
      * data (optional)
        * Data to send back to the previous page
        * The previous page will receive this data in the onPageShown event
  * Example  
  * ```javascript
    //pop to the previous index page
    cobalt.navigate.popTo({ page : "index.html", controller:"myController" });
    ```
* cobalt.navigate.**modal**
  * For an alternative navigation
    * Choose a page and a controller, and push some other pages in it
    * New page appears from the bottom of the app to the top
  * Signature
  * <pre>
      cobalt.navigate.modal(Params)
    </pre>
    * Params 
      * page (mandatory)
        * The html page you want to load from the root web folder
      * controller (optional) 
        * The name of the view you want to load
        * This view should be defined in the cobalt.conf file
      * data (optional) 
        * Data to send to the next page
        * The next page will receive this data in the onPageShown event
  * Example
  * ```javascript
      //open next.html in MyCustomControllerName controller
      cobalt.navigate.modal({ page : "next.html", controller:"myController" });
    ```
* cobalt.navigate.**dismiss**
  * For a page that has been opened with a cobalt.navigate.modal(options)
  * User will be driven back to the page that opened the modal at first time
  * Signature
  * <pre>
      cobalt.navigate.modal(Params)
    </pre>
    * Params
      * data (optional)
        * Data to send back to the previous page
        * The previous page will receive this data in the onPageShown event
  * Example
  * ```javascript
      //dismiss the current modal and navigation stack.
      cobalt.navigate.dismiss();
    ```  
* cobalt.navigate.**replace**  
  ![figure](https://github.com/cobaltians/cobalt/wiki/pictures/replace.png)  
  * To replace the current page with the page you want without changing the app history  
  * The whole Activity or controller is replaced
  * The current page won't be in the navigation stack
  * Signature
  * <pre>
      cobalt.navigate.replace(Params)
    </pre>
    * Params
      * page (mandatory)
        * The html page you want to load from the root web folder
      * controller (optional)
        * The name of the view you want to load
        * This view should be defined in the cobalt.conf file
      * data (optional)
        * Data to send to the next page
        * The next page will receive this data in the onPageShown event
      * animated (optional)
        * Define if the page transition should be animated or not
        * Default to true
      * clearHistory (optional)
        * Boolean to clear the whole navigation history while replacing the current view
        * This sets the next page as the root page of your app
        * Suitable to implement a signIn or signOut function
        * Default is false  
        ![figure](https://github.com/cobaltians/cobalt/wiki/pictures/replaceClearHistory.png)
  * Example
  * ```javascript
      //replace the current page with next.html and a default controller
      cobalt.navigate.replace({ page : "next.html" });

      //replace the current page with next.html and a MyCustomControllerName controller with no animation.
      cobalt.navigate.replace({ page : "next.html", controller:"myController", animated:false });

      //load home.html and sets it as the new root page of your app
      cobalt.navigate.replace({ page : "home.html", clearHistory : true });
    ```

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

