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

Priority runs low to high, i.e. higher numbers are higher priority. Priority is used when a call to play() would cause the number of active streams to exceed the value established by the maxStreams parameter when the SoundPool was created. In this case, the stream allocator will stop the lowest priority stream. If there are multiple streams with the same low priority, it will choose the oldest stream to stop. In the case where the priority of the new stream is lower than all the active streams, the new sound will not play and the play() function will return a streamID of zero.

Let's examine a typical use case: A game consists of several levels of play. For each level, there is a set of unique sounds that are used only by that level. In this case, the game logic should create a new SoundPool object when the first level is loaded. The level data itself might contain the list of sounds to be used by this level. The loading logic iterates through the list of sounds calling the appropriate SoundPool.load() function. This should typically be done early in the process to allow time for decompressing the audio to raw PCM format before they are needed for playback.

Once the sounds are loaded and play has started, the application can trigger sounds by calling SoundPool.play(). Playing streams can be paused or resumed, and the application can also alter the pitch by adjusting the playback rate in real-time for doppler or synthesis effects.

Note that since streams can be stopped due to resource constraints, the streamID is a reference to a particular instance of a stream. If the stream is stopped to allow a higher priority stream to play, the stream is no longer be valid. However, the application is allowed to call methods on the streamID without error. This may help simplify program logic since the application need not concern itself with the stream lifecycle.

In our example, when the player has completed the level, the game logic should call SoundPool.release() to release all the native resources in use and then set the SoundPool reference to null. If the player starts another level, a new SoundPool is created, sounds are loaded, and play resumes.

Reference:   
https://developer.android.com/reference/android/media/SoundPool.html    
http://style77125tech.pixnet.net/blog/post/152442867  


