#### Example: [blog](http://www.badlogicgames.com/wordpress/?p=228)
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

