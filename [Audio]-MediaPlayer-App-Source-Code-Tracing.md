### Introduction

#### State Diagram

* Playback control is managed as a state machine
  * Ovals represent the states a MediaPlayer object
  * Arcs represent the playback control operations that drive the object state transition
    * Arcs with a single arrow head represent synchronous method calls
    * Arcs with a double arrow head represent asynchronous method calls  
  
    ![MediaPlayer State Machine](https://developer.android.com/images/mediaplayer_state_diagram.gif)  
  
    * When **new** or **reset()** is called, it is in the Idle state
      * Error behavior definition
        * Call getCurrentPosition(), getDuration(), getVideoHeight(), getVideoWidth(), setAudioAttributes(AudioAttributes), setLooping(boolean), setVolume(float, float), pause(), start(), stop(), seekTo(int, int), prepare() or prepareAsync() in the Idle state
      * By using **new**, OnErrorListener.onError() won't be called and the object state remains unchanged
      * By using **reset()**,  OnErrorListener.onError() will be invoked and the object will be transferred to the Error state
      * Creation using **new** is in the Idle state, while creation using overloaded **create** methods is in the Prepared state

    * After **release()** is called, it is in the End state    
      * Can no longer be used and there is no way to bring it back to any other state
  
    * Some playback control operation may fail due to 
      * Unsupported audio/video format
      * Poorly interleaved audio/video
      * Resolution too high
      * Streaming timeout
      * Error reporting and recovery is an important concern
        * Player engine invokes a user supplied OnErrorListener.onError() method
        * OnErrorListener must be registered beforehand via setOnErrorListener()
        * If OnErrorListener is not registered, MediaPlayer object still enters the Error state
      * **Reset()** can be called to restore the object to its Idle state  
      * MediaPlayer object must first enter the Prepared state before playback can be started
        * Calling **setDataSource()** transfers a MediaPlayer object to the Initialized state  
      * Two ways to enter the Prepared state
        * Synchronous
          * Call **prepare()**, once prepare() returns, we entered the Prepared state
        * Asynchronous
          * Call **prepareAsync()** to enter Preparing state once prepareAsync() returns
          * If all async work completed, callback to **onPrepared()** of the OnPreparedListener
          * OnPreparedListener is registered by calling **setOnPreparedListener()**
          * If we got the onPrepared() callback, we entered the Prepared state
          * In the Prepared state, properties such as volume, screenOnWhilePlaying, looping can be adjusted
     * To start the playback, **start()** must be called
       * Transfer to the Started state
       * **isPlaying()** can be called to test whether the MediaPlayer object is in the Started state
       * Use OnBufferingUpdateListener.onBufferingUpdate() callback to keep track of the buffering status
         * Subject to streaming audio/video
         * OnBufferingUpdateListener must be registered by calling **setOnBufferingUpdateListener()**
       * Calling start() has not effect on a MediaPlayer object that is already in the Started state
       * Playback can be paused and stopped, and the current playback position can be adjusted
         * Paused : via **pause()**, and enters the Paused state asynchronously 
           * Calling start() to resume playback for a paused MediaPlayer object
           * Calling pause() has no effect on a MediaPlayer object that is already in the Paused state
         * Stop : via **stop()**, and enters the Stopped state
           * Playback cannot be started until **prepare()** or **prepareAsync()**
           * stop() has no effect on a MediaPlayer object that is already in the Stopped state
     * Playback position can be adjusted with a call to asynchronous **seekTo(int, int)** 
       * OnSeekComplete.onSeekComplete() callback to user if the seeking task is finished
       * OnSeekCompleteListener must be registered via setOnSeekCompleteListener()
       * Current playback position can be retrieved with a call to **getCurrentPosition()**
       * Looping mode can be set with **setLooping(boolean)**
         * If set to true, the MediaPlayer object shall remain in the Started state
         * If set to false , OnCompletion.onCompletion() callback is invoked
           * OnCompletionListener must be registered via **setOnCompletionListener()**
           * Engine will enter the PlaybackCompleted state

### Class Data Members and Member functions
  
| Return Type | Func Name | Note |
|-------------|-----------|------|
| void | addTimedTextSource(FileDescriptor fd, String mimeType) | Adds an external timed text source file |
| void | addTimedTextSource(String path, String mimeType) | Adds an external timed text source file |
| void | addTimedTextSource(FileDescriptor fd, long offset, long length, String mime) | Adds an external timed text file |
| void | addTimedTextSource(Context context, Uri uri, String mimeType) | Adds an external timed text source file |
| void | attachAuxEffect(int effectId) | Attaches an auxiliary effect to the player |
| static MediaPlayer | create(Context context, Uri uri, SurfaceHolder holder, AudioAttributes audioAttributes, int audioSessionId) | Same factory method as create(Context, Uri, SurfaceHolder) but that lets you specify the audio attributes and session ID to be used by the new MediaPlayer instance |
| static MediaPlayer | create(Context context, int resid, AudioAttributes audioAttributes, int audioSessionId) | Same factory method as create(Context, int) but that lets you specify the audio attributes and session ID to be used by the new MediaPlayer instance |
| static MediaPlayer | create(Context context, Uri uri, SurfaceHolder holder) | Convenience method to create a MediaPlayer for a given Uri |
| static MediaPlayer | create(Context context, int resid) | Convenience method to create a MediaPlayer for a given resource id |
| static MediaPlayer | create(Context context, Uri uri) | Convenience method to create a MediaPlayer for a given Uri |
| void | deselectTrack(int index) | Deselect a track |
| int | getAudioSessionId() | Returns the audio session ID |
| int | getCurrentPosition() | Gets the current playback position |
| int | getDuration() | Gets the duration of the file |
| PlaybackParams | getPlaybackParams() | Gets the playback params, containing the current playback rate |	
| int | getSelectedTrack(int trackType) | Returns the index of the audio, video, or subtitle track currently selected for playback, The return value is an index into the array returned by getTrackInfo(), and can be used in calls to selectTrack(int) or deselectTrack(int) |
| SyncParams | getSyncParams() | Gets the A/V sync mode |
| MediaTimestamp | getTimestamp() | Get current playback position as a MediaTimestamp |
| TrackInfo[] | getTrackInfo() | Returns an array of track information |
| int | getVideoHeight() | Returns the height of the video |
| int | getVideoWidth() | Returns the width of the video |
| boolean | isLooping() | Checks whether the MediaPlayer is looping or non-looping |
| boolean | isPlaying() | Checks whether the MediaPlayer is playing |
| void | pause() | Pauses playback |
| void | prepare() | Prepares the player for playback, synchronously |
| void | prepareAsync() | Prepares the player for playback, asynchronously |
| void | release() | Releases resources associated with this MediaPlayer object |
| void | reset() | Resets the MediaPlayer to its uninitialized state |
| void | seekTo(int msec) | Seeks to specified time position |
| void | selectTrack(int index) | Selects a track |
| void | setAudioAttributes(AudioAttributes attributes) | Sets the audio attributes for this MediaPlayer |
| void | setAudioSessionId(int sessionId) | Sets the audio session ID |
| void | setAudioStreamType(int streamtype) | This method was deprecated in O. use setAudioAttributes(AudioAttributes) |
| void | setAuxEffectSendLevel(float level) | Sets the send level of the player to the attached auxiliary effect |
| void | setDataSource(AssetFileDescriptor afd) | Sets the data source (AssetFileDescriptor) to use |
| void | setDataSource(FileDescriptor fd) | Sets the data source (FileDescriptor) to use |
| void | setDataSource(FileDescriptor fd, long offset, long length) | Sets the data source (FileDescriptor) to use |
| void | setDataSource(String path) | Sets the data source (file-path or http/rtsp URL) to use |
| void | setDataSource(Context context, Uri uri, Map<String, String> headers) | Sets the data source as a content Uri |
| void | setDataSource(MediaDataSource dataSource) | Sets the data source (MediaDataSource) to use |
| void | setDataSource(Context context, Uri uri) | Sets the data source as a content Uri |
| void | setDisplay(SurfaceHolder sh) | Sets the SurfaceHolder to use for displaying the video portion of the media |
| void | setLooping(boolean looping) | Sets the player to be looping or non-looping |
| void | setNextMediaPlayer(MediaPlayer next) | Set the MediaPlayer to start when this MediaPlayer finishes playback |
| void | setOnBufferingUpdateListener() | Register a callback to be invoked when the status of a network stream's buffer has changed |
| void | setOnCompletionListener() | Register a callback to be invoked when the end of a media source has been reached during playback |
| void | setOnErrorListener() | Register a callback to be invoked when an error has happened during an asynchronous operation |
| void | setOnInfoListener() | Register a callback to be invoked when an info/warning is available |
| void | setOnPreparedListener | Register a callback to be invoked when the media source is ready for playback |
| void | setOnSeekCompleteListener | Register a callback to be invoked when a seek operation has been completed |	
| void | setOnTimedMetaDataAvailableListener | Register a callback to be invoked when a selected track has timed metadata available |
| void | setOnTimedTextListener | Register a callback to be invoked when a timed text is available for display |
| void | setOnVideoSizeChangedListener | Register a callback to be invoked when the video size is known or updated |
| void | setPlaybackParams(PlaybackParams params) | Sets playback rate using PlaybackParams |
| void | setScreenOnWhilePlaying(boolean screenOn) | Control whether we should use the attached SurfaceHolder to keep the screen on while video playback is occurring |
| void | setSurface(Surface surface) | Sets the Surface to be used as the sink for the video portion of the media |
| void | setSyncParams(SyncParams params) | Sets A/V sync mode |
| void | setVideoScalingMode(int mode) |Sets video scaling mode.  |
| void | setVolume(float leftVolume, float rightVolume) | Sets the volume on this player |
| void | setWakeMode(Context context, int mode) | Set the low-level power management behavior for this MediaPlayer |
| void | start() | Starts or resumes playback |
| void | stop() | Stops playback after playback has been stopped or paused |
  
### Coding Guide

#### Manifest

* Internet Permission
  * If you are using MediaPlayer to stream network-based content
  * ```xml
     <uses-permission android:name="android.permission.INTERNET" />
    ```
* Wake Lock Permission
  * If your app needs to keep the screen from dimming or the processor from sleeping
  * If your app needs to use MediaPlayer.setScreenOnWhilePlaying() or MediaPlayer.setWakeMode()
  * ```xml
     <uses-permission android:name="android.permission.WAKE_LOCK" />
    ```

#### Using MediaPlayer

* Media source
  * Local resources
  * ```java
      MediaPlayer mediaPlayer = MediaPlayer.create(context, R.raw.sound_file_1);
      mediaPlayer.start(); // no need to call setDataSource() and prepare(); create() does that for you
    ```
  * Internal URIs, such as one you might obtain from a Content Resolver
  * ```java
      Uri myUri = ....; // initialize Uri here
      MediaPlayer mediaPlayer = new MediaPlayer();
      mediaPlayer.setAudioStreamType(AudioManager.STREAM_MUSIC);
      mediaPlayer.setDataSource(getApplicationContext(), myUri);
      mediaPlayer.prepare(); // sync op, blocking until prepare done
      mediaPlayer.start();
    ```
  * External URLs (streaming)
  * ```java
      String url = "http://........"; // your URL here
      MediaPlayer mediaPlayer = new MediaPlayer();
      mediaPlayer.setAudioStreamType(AudioManager.STREAM_MUSIC);
      mediaPlayer.setDataSource(url);
      mediaPlayer.prepare(); // might take long! (for buffering, etc)
      mediaPlayer.start();
    ```
  
#### Asynchronous Preparation  
* Call to prepare() can take a long time to execute because it might involve fetching and decoding media data
  * Never call it from the UI thread
* Use the prepareAsync() and wait for the onPrepared() callback

#### Releasing the MediaPlayer
* If our activity receives a call to onStop(), we must release the MediaPlayer
  * ```java
      mediaPlayer.release();
      mediaPlayer = null;
    ```
* When this activity is resumed or restarted, we need to create a new MediaPlayer and prepare it again

#### Using MediaPlayer in a Service
  
* If you want your media to play in the background, you must start a Service
  * Control the MediaPlayer instance from the service
  * Embed the MediaPlayer in a **MediaBrowserServiceCompat service**
    * Have it interact with a **MediaBrowserCompat** in another activity
![Running MediaPlayer in the background](https://developer.android.com/guide/topics/media-apps/images/audio-activity-and-service.png)
    * [Read more](https://developer.android.com/guide/topics/media-apps/audio-app/building-an-audio-app.html)

### Examples
* [github](https://github.com/Brady31027/Android_Projects/blob/master/audioPlayer/app/src/main/java/com/ojsb/myapplication/MediaPlayerActivity.java)  
  
### References  
[1]. https://developer.android.com/reference/android/media/MediaPlayer.html  
[2]. https://developer.android.com/guide/topics/media/mediaplayer.html  