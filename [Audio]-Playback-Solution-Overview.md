* MediaPlayer
  * Simplest and most common audio playback class
  * Can be used for video playback as well
* SoundPool
  * Suitable to small audio tracks ( size < 1 MB)
  * Suitable to game sound effects
  * [Details](https://github.com/Brady31027/Android_Projects/wiki/%5BAudio%5D-SoundPool-App-Source-Code-Tracing)
* AudioTrack
  * Support decoded PCM format audio and .wav files which do not need to be decoded
* ExoPlayer
  * Player which is recommended by Google who wants to replace MediaPlayer with this class  
* OpenSL
  * Doesn't export to Java layer, need to develop in C++
  
    
reference: [CN blog](http://www.jianshu.com/p/fee65523a632)