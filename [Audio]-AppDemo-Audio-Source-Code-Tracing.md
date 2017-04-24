
reference: [AppDemo](https://github.com/piterwilson/MP3StreamPlayer/blob/master/src/com/piterwilson/mp3streamplayer/MainActivity.java) 

#### Entry Point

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

  * What is MP3RadioStreamPlayer?
  * What does MP3RadioStreamPlayer.play() do exactly?