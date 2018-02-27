* MediaRecorder functions  
  * | name            | desc |
    |-----------------|------|
    | setAudioSource()  | setup the audio input source |
    | setOutputFormat() | setup the recorded format |
    | setAudioEncoder() | choose the encoder |
    | setOutputFile()   | setup the out file |
    | prepare()         | prepare the recorder |
    | start()           | start recording    |
    | reset()           | reset recording state |
    | resume()          | resume recording   |
    | pause()           | pause recording    |
    | stop()            | stop recording     |
    | release()         | release MediaRecorder object |
* State transitions
  * Init -> Inited -> Configed -> Prepared -> Recording -> Init
    * Init: when the MediaRecorder is created
    * Inited: when setAudioSource() is called when current state is Init
    * Configed: when setOutputFormat() is called when current state is Inited
      * In Configed state, we can call the following functions
        * setAudioEncoder()
        * setOutputFile()
        * setAudioSamplingRate()
        * ...etc
    * Prepared: when prepare() is called when the current state is Configed 
    * Recording: when start() is called when the current state is Prepared
    * Back to Init: when the reset() or stop() is called when the current state is Recording
* Example
```java
 MediaRecorder recorder = new MediaRecorder();
 recorder.setAudioSource(MediaRecorder.AudioSource.MIC);
 recorder.setOutputFormat(MediaRecorder.OutputFormat.THREE_GPP);
 recorder.setAudioEncoder(MediaRecorder.AudioEncoder.AMR_NB);
 recorder.setOutputFile(PATH_NAME);
 recorder.prepare();
 recorder.start();   // Recording is now started
 ...
 recorder.stop();
 recorder.reset();   // You can reuse the object by going back to setAudioSource() step
 recorder.release(); // Now the object cannot be reused
```
* [More references](https://developer.android.com/reference/android/media/MediaRecorder.html)