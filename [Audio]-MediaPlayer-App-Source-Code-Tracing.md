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
  
Calling setDataSource(FileDescriptor), or setDataSource(String), or setDataSource(Context, Uri), or setDataSource(FileDescriptor, long, long), or setDataSource(MediaDataSource) transfers a MediaPlayer object in the Idle state to the Initialized state.
An IllegalStateException is thrown if setDataSource() is called in any other state.
It is good programming practice to always look out for IllegalArgumentException and IOException that may be thrown from the overloaded setDataSource methods.


### Class Data Members and Member functions

### Examples

### References  
[1]. https://developer.android.com/reference/android/media/MediaPlayer.html  
[2]. https://developer.android.com/guide/topics/media/mediaplayer.html  