### Prerequisites
* Git
* Android Studio
  
### First Sample Code
* Clone from official git
* <pre>
    git clone https://github.com/Cobaltians-Samples/Samples-HelloWorld-Android.git
  </pre>
* cd to ./Samples-HelloWorld-Android and init sub-modules
* <pre>
    git submodule update --init
  </pre>
* Use Android Studio to open the cloned project and run it
  * Snapshot   
    <img src="https://github.com/Brady31027/Android_Projects/blob/master/cobalt/snapshot/helloWorld.png" width="240">
  
#### Source Tree
* Base on HelloWorld sample  
  <img src="https://github.com/Brady31027/Android_Projects/blob/master/cobalt/snapshot/sourceTree.png">
* Explanation:
  * main/java/: Native side
  * main/assets/www/: Web side
    * Each page is a html file and use localStorage to keep a context between them
    * All the html pages will have to load **cobalt.js** to be able to use Cobalt capabilities
   
#### Basic Usage
* Include cobalt.js to your HTML documents
* Call **cobalt.init()** once the page is ready
* ```html
   <!DOCTYPE html>
   <html>
       <head>
           <meta http-equiv="Content-Type" content="text/html; charset=UTF-8" />
           <meta name="viewport" content="initial-scale=1.0, user-scalable=no, minimum-scale=1.0, maximum-scale=1.0"/>
           <link rel="stylesheet" href="css/style.css"/>
       </head>
       <body>
           <p>Hello Cobaltian !</p>
           <script type="text/javascript" src="js/cobalt/cobalt.min.js"></script>
           <script>
               document.addEventListener("DOMContentLoaded", function() {          
                   cobalt.init({
                       debug : true
                       //debugInBrowser : true
                       events : {
                           //add your own handlers here, if any
                           "pullToRefresh" : function(data,callback){
                                cobalt.log('pullToRefresh received');
                                cobalt.sendCallback(callback);
                            }
                       }
                   });
                   cobalt.log('hello world !');
               });
           </script>
       </body>
   </html>
  ```
   
* Explanation
  * Use DOMContentLoaded to know when DOM is loaded
  * cobalt.init() is the only mandatory function we'll need to create a cobalt app
  * It should be executed as soon as the DOM is ready
    * No cobalt functions called until cobalt.init() is called
  * Function signature
  * <pre>
      cobalt.init(options)
    </pre>
    * options is an optional key/value javascript object where every key is optional
    * debug : Boolean that allows debugging on device. Enable cobalt.log. Default is false.
    * events : A key/value javascript object to set a first set of handlers to catch events from the native side
      * Example:
      * ```javascript
          cobalt.init({
             debug : true,
             events : {
                 "hello" : function(data,callback){
                      cobalt.log('native said hello!');
                  }
             }
          });
        ```
    * debugInBrowser : Boolean to disable native calls and log everything in the web console instead
      * Use this to debug your app in the browser and don't forget it when you deploy on a device
    * debugInDiv : Boolean to add a cobalt log div at the end of the body
      * This div will contain every exchange between the web and the native