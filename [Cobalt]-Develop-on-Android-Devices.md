### Adding Cobalt module to Android Project

* Source structure in the downloaded libs/src
  
![source tree](https://github.com/Brady31027/Android_Projects/blob/master/cobalt/snapshot/cobaltLib.png)
  
* Open Android Studio
  * Select File > New > Import Module
    * Probably need to modify gradle files 
    * API 24 (M) is preferred
  * Browse to the Cobalt directory and then to the Android sources folder
    * < cobalt >/Android/
  * Project source tree after importing Cobalt  
  ![proj tree after import](https://github.com/Brady31027/Android_Projects/blob/master/cobalt/snapshot/import_module.png)

### Inspection and Debugging

Inspect your opened WebViews by opening a new Chrome tab with this url: 
<pre>
chrome://inspect/#devices
</pre>
