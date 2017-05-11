#### Enable debugInBrowser

* Enable debug flag in cobalt.init
* ```javascript
    cobalt.init({
        debug : true,
        debugInBrowser : true,
    });
  ```
  
#### Test Event Handlers

* Add event handler to cobalt.init() as well
* ```javascript
    cobalt.init({
        debug : true,
        debugInBrowser : true,
        events : {
            "sayHello" : function( data, callback ){
                cobalt.log('native is saying hello and sent data=', data)
             }
        }
    });
  ```

* Open the javascript console and try :
* ```javascript
    cobalt.events.sayHello({ some : "values" })
  ```

#### Test a callback

* Sent an event to the native side and defined a callback like this :
* ```javascript
    cobalt.sendEvent('doSomething',{ some : "data"}, function(data){
        cobalt.log('task is finished and data is', data);
    });
  ```
  * Output should be like the following in the javascript console :
  * <pre>
      sending {"type":"event","event":"doSomething","data":{ "some" : "data"}, callback : 2}
    </pre>
* Test callback with something like this in the javascript console :
* ```javascript
    cobalt.callbacks[2]({ result : 42});
  ```

#### Navigation

Navigation is disabled in debugInBrowser mode. But if you press the 'ctrl' key of your keyboard while doing a cobalt.navigate command, we try to open or close the page in your browser. 
  
#### Limitations
* Toasts will just be logged instead
* pullToRefresh and infiniteScroll will have to be triggered by hand with cobalt.userEvents.pullToRefresh('foo','bar')