* Setup
  * build.gradle (Module:app)
    * compileSdkVersion, buildToolsVersion = 25, 25.0.+
    * minSdkVersion = 24+
    * targetSdkVersion = 25
    * dependencies
    * <pre>
       dependencies {
        compile fileTree(dir: 'libs', include: ['*.jar'])
        provided 'com.google.android.things:androidthings:0.3.1-devpreview'
       }
      </pre>
  * AndroidManifest.xml
    * add android things libs
    * ```xml
       <uses-library android:name="com.google.android.things"/>
      ``` 
    * remove android:roundIcon, android:supportsRtl, and android:theme
  * If everything is ready, we can see the following devices shown in Android Studio
  * <pre>
     Unknown Iot_rpi3 Android 7.0, API 24
    </pre>