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

### Examples

### References  
[1]. https://developer.android.com/reference/android/media/MediaPlayer.html  
[2]. https://developer.android.com/guide/topics/media/mediaplayer.html  