#### Introduction

* A SoundPool is a collection of samples that can be loaded into memory from 
  * A resource inside the APK
  * A file in the file system  
  
* SoundPool library uses the MediaPlayer service to decode the audio into a raw 16-bit PCM mono or stereo stream
  * Low CPU loading
  * Low latency of decompressing during playback  
  
* Be able to manage the number of audio streams being rendered at once
  * maxStreams parameter in constructor sets the maximum number of streams that can be played at a time
    * 同時播放多個音效
  * If the maximum number of streams is exceeded, automatically stop a previously playing stream
    * Stop rules
      * Priority
        * If the priority of the incoming new stream is lower than all the active streams, return zero as streamID
      * If priorities are the same, compare the age further
  * Limiting the maximum number of streams for the following purposes
    * Cap CPU loading
    * Reducing the likelihood that audio mixing will impact visuals or UI performance
      * Soundpool 跑在 UI thread?  
  
* Sounds can be looped by setting a non-zero loop value
  * -1 : loop forever
    * App must explicitly call the stop() function to stop the sound
  * Any other non-zero value will cause the sound to repeat the specified number of times
    * 3 causes the sound to play a total of 4 times ( repeat 3 times beside to the first time)  
  
* Playback rate can also be changed
  * 1.0 causes the sound to play at its original frequency
  * 2.0 causes the sound to play at twice its original frequency (2X)
  * 0.5 causes it to play at half its original frequency (.5X)
  * Domain range is [0.5, 2.0]  
  
* Loading logic iterates through the list of sounds calling the appropriate SoundPool.load()
  * Should be done early in the process to allow time for decompressing the audio to raw PCM format  
  
* App can trigger sounds by calling SoundPool.play()
  * Can be paused or resumed
  * Can also alter the pitch by adjusting the playback  
  
* streamID is a reference to a particular instance of a stream
  * If the stream is stopped for priority issue, the stream is no longer be valid
    * App is allowed to call methods on the streamID without error ( But there is no sound)  
  
* When complete playing, we should release the resource
  * Call SoundPool.release() to release all the native resources
  * Set the SoundPool reference to null

Reference:   
https://developer.android.com/reference/android/media/SoundPool.html    
http://style77125tech.pixnet.net/blog/post/152442867  


