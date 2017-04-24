![architecture](https://source.android.com/devices/audio/images/ape_fwk_audio.png)


#### Example 1: [blog](http://www.badlogicgames.com/wordpress/?p=228)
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

```java
public class MainActivity extends Activity implements MP3RadioStreamDelegate {
        ...
	@Override
	protected void onCreate(Bundle savedInstanceState) {
		super.onCreate(savedInstanceState);
		setContentView(R.layout.activity_main);
		
		mPlayButton = (Button) this.findViewById(R.id.button1);
		mPlayButton.setOnClickListener(new View.OnClickListener() {
			
			@Override
			public void onClick(View v) {
				play();
			}
		});
		mStopButton = (Button) this.findViewById(R.id.button2);
		mStopButton.setOnClickListener(new View.OnClickListener() {
			
			@Override
			public void onClick(View v) {
				stop();
			}
		});
		mProgressBar = (ProgressBar) this.findViewById(R.id.progressBar1);
		
		showGUIStopped();

	}
```

#### Play function
```java
        private void play()
	{
		if(player != null)
		{
			player.stop();
			player.release();
			player = null;
			
		}
		
		player = new MP3RadioStreamPlayer();
		player.setUrlString("http://icecast.omroep.nl:80/radio1-sb-mp3");
		player.setDelegate(this);
		
		showGUIBuffering();
		
		try {
			player.play();
		} catch (IOException e) {
			e.printStackTrace();
		}
	}
```
  * Obviously MP3RadioStreamDelegate is an Interface
  * ```java
    public interface MP3RadioStreamDelegate {
	    public void onRadioPlayerPlaybackStarted(MP3RadioStreamPlayer player);
	    public void onRadioPlayerStopped(MP3RadioStreamPlayer player);
	    public void onRadioPlayerError(MP3RadioStreamPlayer player);
	    public void onRadioPlayerBuffering(MP3RadioStreamPlayer player);
    }
    ```
    * Because MainActivity implements MP3RadioStreamDelegate, MainActivity must override these functions
      * onRadioPlayerPlaybackStarted()
      *  ```java
         @Override
         public void onRadioPlayerPlaybackStarted(MP3RadioStreamPlayer player) {
              Log.i(TAG, "onRadioPlayerPlaybackStarted");
              this.runOnUiThread(new Runnable(){
                  @Override
                  public void run() {
                     showGUIPlaying();
                  }
              });
         } 
         ```
      * onRadioPlayerStopped()
      * ```java
        @Override
        public void onRadioPlayerStopped(MP3RadioStreamPlayer player) {
            this.runOnUiThread(new Runnable(){
                @Override
                public void run() {
                    showGUIStopped();
                }
            });	
        }
        ``` 
      * onRadioPlayerError()
      * ```java
        @Override
        public void onRadioPlayerError(MP3RadioStreamPlayer player) {
            this.runOnUiThread(new Runnable(){
                @Override
                public void run() {
                    showGUIStopped();
                }
            });	
        }
        ```
      * onRadioPlayerBuffering()
      * ```java
        @Override
        public void onRadioPlayerBuffering(MP3RadioStreamPlayer player) {
            this.runOnUiThread(new Runnable(){
                @Override
                public void run() {
                    showGUIBuffering();
                }
            });	
        }
        ```
      * Aforementioned functions are obviously **doing GUI things**, skip them for now

  * What does MP3RadioStreamPlayer.play() do exactly?
  * ```java
    // Attempts to fetch mp3 data from the mUrlString location, decode it and feed it to an AudioTrack instance
     public void play() throws IOException
     {
          mState = State.Retrieving;
          mDelegateHandler.onRadioPlayerBuffering(MP3RadioStreamPlayer.this);
          doStop = false;
          bufIndexCheck = 0;
          lastInputBufIndex = -1;

          myTimerTask= new CheckProgressTimerTask();
          myTimer = new Timer();
          myTimer.scheduleAtFixedRate(myTimerTask, 0, 1000); //(timertask,delay,period)
	
          new DecodeOperation().executeOnExecutor(AsyncTask.THREAD_POOL_EXECUTOR);	
     }
    ```
    * AsyncTask
    ```java
    private class DecodeOperation extends AsyncTask<Void, Void, Void> {
        @Override
        protected Void doInBackground(Void... values) {	
              MP3RadioStreamPlayer.this.decodeLoop();
              return null;
        }
        ...
    }
    ```
  * Go deeper to decodeLoop()
  * ```java
    private void decodeLoop()
    {	
        ByteBuffer[] codecInputBuffers;
        ByteBuffer[] codecOutputBuffers;
        
        // extractor gets information about the stream
        extractor = new MediaExtractor();
        try {
            extractor.setDataSource(this.mUrlString);
        } catch (Exception e) {
            mDelegateHandler.onRadioPlayerError(MP3RadioStreamPlayer.this);
            return;
        }
        
        MediaFormat format = extractor.getTrackFormat(0);
        String mime = format.getString(MediaFormat.KEY_MIME);
        
        // the actual decoder
        codec = MediaCodec.createDecoderByType(mime);
        codec.configure(format, null /* surface */, null /* crypto */, 0 /* flags */);
        codec.start();
        codecInputBuffers = codec.getInputBuffers();
        codecOutputBuffers = codec.getOutputBuffers();
       
        // get the sample rate to configure AudioTrack
        int sampleRate = format.getInteger(MediaFormat.KEY_SAMPLE_RATE);
		
        Log.i(LOG_TAG,"mime "+mime);
        Log.i(LOG_TAG,"sampleRate "+sampleRate);

        audioTrack = new AudioTrack(  AudioManager.STREAM_MUSIC, 
                                      sampleRate, 
                                      AudioFormat.CHANNEL_OUT_STEREO, 
                                      AudioFormat.ENCODING_PCM_16BIT, 
                                      AudioTrack.getMinBufferSize (sampleRate, 
                                                                   AudioFormat.CHANNEL_OUT_STEREO,
                                                                   AudioFormat.ENCODING_PCM_16BIT ), 
                                      AudioTrack.MODE_STREAM );
        
        // start playing, we will feed you later
        audioTrack.play();
        extractor.selectTrack(0);

        // start decoding
        final long kTimeOutUs = 10000;
        MediaCodec.BufferInfo info = new MediaCodec.BufferInfo();
        boolean sawInputEOS = false;
        boolean sawOutputEOS = false;
        int noOutputCounter = 0;
        int noOutputCounterLimit = 50;
        while (!sawOutputEOS && noOutputCounter < noOutputCounterLimit && !doStop) {
            noOutputCounter++;
            if (!sawInputEOS) {	
                   inputBufIndex = codec.dequeueInputBuffer(kTimeOutUs);
                   bufIndexCheck++;
                   if (inputBufIndex >= 0) {
                        ByteBuffer dstBuf = codecInputBuffers[inputBufIndex];
                        int sampleSize = extractor.readSampleData(dstBuf, 0 /* offset */);
                        long presentationTimeUs = 0;
                        if (sampleSize < 0) {
                            Log.d(LOG_TAG, "saw input EOS.");
                            sawInputEOS = true;
                            sampleSize = 0;
                        } else {
                            presentationTimeUs = extractor.getSampleTime();
                        }
                    
                    	codec.queueInputBuffer(  inputBufIndex,
                                                 0 /* offset */,
                                                 sampleSize,
                                                 presentationTimeUs,
                                                 sawInputEOS ? MediaCodec.BUFFER_FLAG_END_OF_STREAM : 0);          

                        if (!sawInputEOS) {
                            extractor.advance();
                        }
                  } // if (inputBufIndex >= 0)
                  else
                  {
                      Log.e(LOG_TAG, "inputBufIndex " +inputBufIndex);
                  }
            } // if (!sawInputEOS)

            int res = codec.dequeueOutputBuffer(info, kTimeOutUs);
            if (res >= 0) {
                if (info.size > 0) {
                    noOutputCounter = 0;
                }
                int outputBufIndex = res;
                ByteBuffer buf = codecOutputBuffers[outputBufIndex];
                final byte[] chunk = new byte[info.size];
                buf.get(chunk);
                buf.clear();
                if(chunk.length > 0){        	
                    audioTrack.write(chunk,0,chunk.length);
                    if(this.mState != State.Playing)
                    {
                         mDelegateHandler.onRadioPlayerPlaybackStarted(MP3RadioStreamPlayer.this);
                    }
                    this.mState = State.Playing;
                }
                codec.releaseOutputBuffer(outputBufIndex, false /* render */);
                if ((info.flags & MediaCodec.BUFFER_FLAG_END_OF_STREAM) != 0) {
                    Log.d(LOG_TAG, "saw output EOS.");
                    sawOutputEOS = true;
                }
           } else if (res == MediaCodec.INFO_OUTPUT_BUFFERS_CHANGED) { // if (res >= 0)
                codecOutputBuffers = codec.getOutputBuffers();
                Log.d(LOG_TAG, "output buffers have changed.");
           } else if (res == MediaCodec.INFO_OUTPUT_FORMAT_CHANGED) {
                MediaFormat oformat = codec.getOutputFormat();
                Log.d(LOG_TAG, "output format has changed to " + oformat);
            } else {
                Log.d(LOG_TAG, "dequeueOutputBuffer returned " + res);
            }
        } // while (!sawOutputEOS && noOutputCounter < noOutputCounterLimit && !doStop)
        
        Log.d(LOG_TAG, "stopping..."); // done playing
        relaxResources(true);  
        this.mState = State.Stopped;
        doStop = true;
        
    	// attempt reconnect
        if(sawOutputEOS)
        {
            try {
               MP3RadioStreamPlayer.this.play();
               return;
            } catch (IOException e) {
               e.printStackTrace();
            }
        }  
        
        if(noOutputCounter >= noOutputCounterLimit)
        {
            mDelegateHandler.onRadioPlayerError(MP3RadioStreamPlayer.this);
        }
        else
        {
            mDelegateHandler.onRadioPlayerStopped(MP3RadioStreamPlayer.this);
        }
    } // private void decodeLoop
    ```  

