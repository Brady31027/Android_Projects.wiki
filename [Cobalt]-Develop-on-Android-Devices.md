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
  * For default activity, set Cobalt resource path instead of setContentView()
  ```java
    public class MainActivity extends Activity {
        @Override
        protected void onCreate(Bundle savedInstanceState) {
            super.onCreate(savedInstanceState);
            //setContentView(R.layout.activity_main);
            Cobalt.getInstance(this).setResourcePath("www/common/");
        }
    }
  ```
* Modify AndroidManifest.xml
  * android:name attribute
  * ```xml
         <application
           android:allowBackup="true"
           android:icon="@mipmap/ic_launcher"
           android:label="@string/app_name"
           android:roundIcon="@mipmap/ic_launcher_round"
           android:supportsRtl="true"
           android:theme="@style/AppTheme">
           <activity android:name=".activities.MainCobaltActivity" <!-- Our Cobalt Activity -->
                     android:label="@string/app_name">
              <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
              </intent-filter>
           </activity>
        </application>
    ```


### Inspection and Debugging

Inspect your opened WebViews by opening a new Chrome tab with this url: 
<pre>
chrome://inspect/#devices
</pre>
