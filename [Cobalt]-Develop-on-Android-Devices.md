### Adding Cobalt module to Android Project

* Source structure in the downloaded libs/src
  
![source tree](https://github.com/Brady31027/Android_Projects/blob/master/cobalt/snapshot/cobaltLib.png)
  
* Open Android Studio
  * Select File > New > Import Module
    * Probably need to modify Gradle files 
    * API 24 (M) is preferred
  * Browse to the Cobalt directory and then to the Android sources folder
    * < cobalt >/Android/
  * Project source tree after importing Cobalt  
  ![proj tree after import](https://github.com/Brady31027/Android_Projects/blob/master/cobalt/snapshot/import_module.png)
  * Gradle files fine-tuning
    * Now, we should have three Gradle files
      * build.gradle (Project: CobaltHelloWorld)
      * build.gradle (Module: app)
      * build.gradle (Module: Cobalt)
    * Remember to add Module: Cobalt as the compile dependency to Module: app
    * <pre>
         dependencies {
            ...
            compile project(':Cobalt')
         }
      </pre> 
      * In this case, we can call Cobalt functions and use its data in the app module

### Adding Launching Activity

* Create activities folder and fragments folder
  * Create EntryCobaltActivity file which extends CobaltActivity
    * Once we extends CobaltActivity, AndroidStudio will ask us to implement **getFragment()** function
    * getFragment() will return a CobaltFragment, therefore we need to implement our CobaltFrament class
  ```java
    public class MainCobaltActivity extends CobaltActivity {
        protected CobaltFragment getFragment() {
            return Cobalt.getInstance(this).getFragmentForController(MainCobaltFragment.class, "default", "index.html");
        }
    }
  ``` 
  * Create EntryCobaltFragment file which extends CobaltFragment
    * Similarly, once we extends CobaltFragment, AndroidStudio will ask us to implement necessary functions
  ```java
    public class MainCobaltFragment extends CobaltFragment {
        @Override
        protected boolean onUnhandledCallback(String callback, JSONObject data) {
            return false;
        }
        @Override
        protected boolean onUnhandledEvent(String event, JSONObject data, String callback) {
            return false;
        }
        @Override
        protected void onUnhandledMessage(JSONObject message) {
        }
    }
  ```
* Redirect launching pages/activity
  * For default activity
    * Change it to an application instead of an activity
    * Set Cobalt resource path instead of setContentView()
  ```java
    public class MainApplication extends Application { // it's a application!
        @Override
        public void onCreate() { // change to public, and it doesn't need params
            super.onCreate(); // application onCreate() doesn't need params such Bundle
            //setContentView(R.layout.activity_main);
            Cobalt.getInstance(this).setResourcePath("www/common/");
        }
    }
  ```
* Modify AndroidManifest.xml
  * android:name attribute
  * ```xml
         <application
           android:name=".MainApplication" <!-- Don't forget this ! -->
           android:allowBackup="true"
           android:icon="@mipmap/ic_launcher"
           android:label="@string/app_name" <!-- Remove roundIcon and supportsRtl -->
           android:theme="@style/AppTheme"> <!-- Remember to check style.xml, probably needs to use compact theme -->
           <activity android:name=".activities.MainCobaltActivity" <!-- Our Cobalt Activity -->
                     android:label="@string/app_name">
              <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
              </intent-filter>
           </activity>
        </application>
    ```
* Check style.xml
* ```xml
   <resources>
      <style name="AppBaseTheme" parent="Theme.AppCompat.Light"></style>
      <style name="AppTheme" parent="Theme.Cobalt.Light"></style>
   </resources>
  ```

### Inspection and Debugging

Inspect your opened WebViews by opening a new Chrome tab with this url: 
<pre>
chrome://inspect/#devices
</pre>
