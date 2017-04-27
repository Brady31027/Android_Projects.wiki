### Introduction

* AudioTrack class manages and plays a **single** audio resource for Java applications
* Allow streaming of PCM audio buffers to the audio sink for playback
  * Achieved by "pushing" the data to the AudioTrack object
    * write(byte[], int, int)
    * write(short[], int, int)
    * write(float[], int, int, int)  
  
* An AudioTrack instance can operate under two modes: **static** or **streaming**
  * Streaming mode
    * App writes a continuous stream of data to the AudioTrack using one of the write() methods
    * Blocking ops
      * Return when the data has been transferred from the Java layer to the native layer and queued for playback
    * Useful subject to the following cases
      * Too big to fit in memory because of 
        * Long duration of the sound to play
        * High audio quality (high sampling rate, bits per sample ...)
      * Received or generated while previously queued audio is playing
    * Initialization
      * Buffer size
        * Chunks of sizes less than or equal to the total buffer size
  * Static mode
    * Dealing with short sounds that fit in memory
    * Need to be played with the smallest latency
    * E.g. Preferred for UI and game sounds that are played often
    * Initialization
      * Buffer size
        * Maximum size of the sound that can be played from it
      * How long an AudioTrack can play before running out of data
    
### State

| Type | State | Note |
|------|-------|------|
| int | PLAYSTATE_PAUSED | indicates AudioTrack state is paused |
| int | PLAYSTATE_PLAYING | indicates AudioTrack state is playing |
| int | PLAYSTATE_STOPPED | indicates AudioTrack state is stopped |
| int | STATE_INITIALIZED | State of an AudioTrack that is ready to be used |
| int | STATE_NO_STATIC_DATA | State of a successfully initialized AudioTrack that uses static data, but that hasn't received that data yet |
| int | STATE_UNINITIALIZED | State of an AudioTrack that was not successfully initialized upon creation |
  
### Public Methods
| Return Type | Function Name | Note |
|-------------|---------------|------|
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |

void	addOnRoutingChangedListener(AudioTrack.OnRoutingChangedListener listener, Handler handler)
This method was deprecated in API level 24. users should switch to the general purpose AudioRouting.OnRoutingChangedListener class instead.
void	addOnRoutingChangedListener(AudioRouting.OnRoutingChangedListener listener, Handler handler)
Adds an AudioRouting.OnRoutingChangedListener to receive notifications of routing changes on this AudioTrack.
int	attachAuxEffect(int effectId)
Attaches an auxiliary effect to the audio track.
static void	deprecateStreamTypeForPlayback(int streamType, String className, String opName)
Use to generate warning or exception in legacy code paths that allowed passing stream types to qualify audio playback.
void	flush()
Flushes the audio data currently queued for playback.
int	getAudioFormat()
Returns the configured audio data encoding.
int	getAudioSessionId()
Returns the audio session ID.
int	getBufferCapacityInFrames()
Returns the maximum size of the AudioTrack buffer in frames.
int	getBufferSizeInFrames()
Returns the effective size of the AudioTrack buffer that the application writes to.
int	getChannelConfiguration()
Returns the configured channel position mask.
int	getChannelCount()
Returns the configured number of channels.
AudioFormat	getFormat()
Returns the configured AudioTrack format.
static float	getMaxVolume()
Returns the maximum gain value, which is greater than or equal to 1.0.
static int	getMinBufferSize(int sampleRateInHz, int channelConfig, int audioFormat)
Returns the estimated minimum buffer size required for an AudioTrack object to be created in the MODE_STREAM mode.
static float	getMinVolume()
Returns the minimum gain value, which is the constant 0.0.
static int	getNativeOutputSampleRate(int streamType)
Returns the output sample rate in Hz for the specified stream type.
int	getNotificationMarkerPosition()
Returns marker position expressed in frames.
int	getPlayState()
Returns the playback state of the AudioTrack instance.
int	getPlaybackHeadPosition()
Returns the playback head position expressed in frames.
PlaybackParams	getPlaybackParams()
Returns the current playback parameters.
int	getPlaybackRate()
Returns the current playback sample rate rate in Hz.
int	getPositionNotificationPeriod()
Returns the notification update period expressed in frames.
AudioDeviceInfo	getPreferredDevice()
Returns the selected output specified by setPreferredDevice(AudioDeviceInfo).
AudioDeviceInfo	getRoutedDevice()
Returns an AudioDeviceInfo identifying the current routing of this AudioTrack.
int	getSampleRate()
Returns the configured audio source sample rate in Hz.
int	getState()
Returns the state of the AudioTrack instance.
int	getStreamType()
Returns the volume stream type of this AudioTrack.
boolean	getTimestamp(AudioTimestamp timestamp)
Poll for a timestamp on demand.
int	getUnderrunCount()
Returns the number of underrun occurrences in the application-level write buffer since the AudioTrack was created.
void	pause()
Pauses the playback of the audio data.
void	play()
Starts playing an AudioTrack.
void	release()
Releases the native AudioTrack resources.
int	reloadStaticData()
Sets the playback head position within the static buffer to zero, that is it rewinds to start of static buffer.
void	removeOnRoutingChangedListener(AudioTrack.OnRoutingChangedListener listener)
This method was deprecated in API level 24. users should switch to the general purpose AudioRouting.OnRoutingChangedListener class instead.
void	removeOnRoutingChangedListener(AudioRouting.OnRoutingChangedListener listener)
Removes an AudioRouting.OnRoutingChangedListener which has been previously added to receive rerouting notifications.
int	setAuxEffectSendLevel(float level)
Sets the send level of the audio track to the attached auxiliary effect attachAuxEffect(int).
int	setBufferSizeInFrames(int bufferSizeInFrames)
Limits the effective size of the AudioTrack buffer that the application writes to.
int	setLoopPoints(int startInFrames, int endInFrames, int loopCount)
Sets the loop points and the loop count.
int	setNotificationMarkerPosition(int markerInFrames)
Sets the position of the notification marker.
int	setPlaybackHeadPosition(int positionInFrames)
Sets the playback head position within the static buffer.
void	setPlaybackParams(PlaybackParams params)
Sets the playback parameters.
void	setPlaybackPositionUpdateListener(AudioTrack.OnPlaybackPositionUpdateListener listener, Handler handler)
Sets the listener the AudioTrack notifies when a previously set marker is reached or for each periodic playback head position update.
void	setPlaybackPositionUpdateListener(AudioTrack.OnPlaybackPositionUpdateListener listener)
Sets the listener the AudioTrack notifies when a previously set marker is reached or for each periodic playback head position update.
int	setPlaybackRate(int sampleRateInHz)
Sets the playback sample rate for this track.
int	setPositionNotificationPeriod(int periodInFrames)
Sets the period for the periodic notification event.
boolean	setPreferredDevice(AudioDeviceInfo deviceInfo)
Specifies an audio device (via an AudioDeviceInfo object) to route the output from this AudioTrack.
int	setStereoVolume(float leftGain, float rightGain)
This method was deprecated in API level 21. Applications should use setVolume(float) instead, as it more gracefully scales down to mono, and up to multi-channel content beyond stereo.
int	setVolume(float gain)
Sets the specified output gain value on all channels of this track.
void	stop()
Stops playing the audio data.
int	write(float[] audioData, int offsetInFloats, int sizeInFloats, int writeMode)
Writes the audio data to the audio sink for playback (streaming mode), or copies audio data for later playback (static buffer mode).
int	write(short[] audioData, int offsetInShorts, int sizeInShorts)
Writes the audio data to the audio sink for playback (streaming mode), or copies audio data for later playback (static buffer mode).
int	write(byte[] audioData, int offsetInBytes, int sizeInBytes)
Writes the audio data to the audio sink for playback (streaming mode), or copies audio data for later playback (static buffer mode).
int	write(ByteBuffer audioData, int sizeInBytes, int writeMode)
Writes the audio data to the audio sink for playback (streaming mode), or copies audio data for later playback (static buffer mode).
int	write(ByteBuffer audioData, int sizeInBytes, int writeMode, long timestamp)
Writes the audio data to the audio sink for playback in streaming mode on a HW_AV_SYNC track.
int	write(short[] audioData, int offsetInShorts, int sizeInShorts, int writeMode)
Writes the audio data to the audio sink for playback (streaming mode), or copies audio data for later playback (static buffer mode).
int	write(byte[] audioData, int offsetInBytes, int sizeInBytes, int writeMode)
Writes the audio data to the audio sink for playback (streaming mode), or copies audio data for later playback (static buffer mode).

### Example: [blog](http://www.badlogicgames.com/wordpress/?p=228)
* Sample code
    * ```java
       public class AndroidAudioDevice
       {
           AudioTrack track;
           short[] buffer = new short[1024];
	
           public AndroidAudioDevice( )
           {
               int minSize =AudioTrack.getMinBufferSize( 44100, 
                                      AudioFormat.CHANNEL_CONFIGURATION_MONO, 
                                      AudioFormat.ENCODING_PCM_16BIT );

               track = new AudioTrack( AudioManager.STREAM_MUSIC, 
                                       44100, 
                                       AudioFormat.CHANNEL_CONFIGURATION_MONO, 
                                       AudioFormat.ENCODING_PCM_16BIT, 
                                       minSize, 
                                       AudioTrack.MODE_STREAM);
               track.play();        
           }	   
 
           public void writeSamples(float[] samples) 
           {	
              fillBuffer( samples );
              track.write( buffer, 0, samples.length );
           }
 
           private void fillBuffer( float[] samples )
           {
             if( buffer.length < samples.length )
                buffer = new short[samples.length];
 
             for( int i = 0; i < samples.length; i++ )
                buffer[i] = (short)(samples[i] * Short.MAX_VALUE);;
           }		
       }
      ```
      * Determine the minimum buffer size for AudioTrack
        * Frame size = channel * depth_bit * sample_rate
        * Use AudioTrack.getMinBufferSize() to set the size
          * sample_rate: 44100
          * channel: AudioFormat.CHANNEL_CONFIGURATION_MONO
          * depth_bit: AudioFormat.ENCODING_PCM_16BIT
        * This buffer size is used by the AudioTrack internally
          * For a buffer it stores all the samples we’ll write
          * If the buffer is full, it will flush to the audio hardware
      * Instantiate an AudioTrack
        * Decide the stream type: AudioManager.STREAM_MUSIC
        * Sample_rate: 44100
        * Channel: AudioFormat.CHANNEL_CONFIGURATION_MONO
        * Depth_bit: AudioFormat.ENCODING_PCM_16BIT
        * AudioTrack type: AudioTrack.MODE_STREAM
      * Call AudioTrack.play() to bind the track
        * And we are ready to write samples to the buffer
      * Domain range of PCM data is [-1,1]
        * Use AndroidAudioDevice.writeSamples( ) to mock data
        * Call AudioDevice.fillBuffer() to converted to 16-bit signed PCM format
        * Simply write it to the AudioTrack via AudioTrack.write()
          * Pass a buffer which contains our PCM samples in
          * Pass an offset into the array
          * Pass the number of samples to use from the offset on
      * Design the Activity to leverage the AndroidAudioDevice() class
      * ```java
         public class AudioTest extends Activity
         {	    
             @Override
             public void onCreate(Bundle savedInstanceState) 
             {
                 super.onCreate(savedInstanceState);                      

                 new Thread( new Runnable( ) 
                                 {
                                    public void run( )
                                    {        		
                                       final float frequency = 440;
                                       float increment = (float)(2*Math.PI) * frequency / 44100; 
                                       float angle = 0;
                                       AudioDevice device = new AndroidAudioDevice( );
                                       float samples[] = new float[1024];
               
                                       while( true )
                                       {
                                           for( int i = 0; i < samples.length; i++ )
                                           {
                                               samples[i] = (float)Math.sin( angle );
                                               angle += increment;
                                           }
                       
                                           device.writeSamples( samples );
                                       }        	
                                    } //run
                                 } ).start(); // runable
             }
         }
        ```
      * Summary and Conclusion
        * If you don’t write to it constantly it will pause itself
        * Internal buffer has to be filled up completely thus it can be flush
          * Noticeable latency
        * AudioTrack.write() is a blocking method blocks
          * Do all the audio mixing in worker threads


#### Example 2: [github](https://github.com/piterwilson/MP3StreamPlayer/blob/master/src/com/piterwilson/mp3streamplayer/MainActivity.java) 

