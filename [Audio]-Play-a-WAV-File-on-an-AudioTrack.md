### Note
* Use Static mode, we may need to load the WAV file and convert it to the PCM file
  * Refer to the following case
* Use Stream mode, please refer to [StackOverflow](http://stackoverflow.com/questions/7372813/android-audiotrack-playing-wav-file-getting-only-white-noise)


***


#### Introduction
  
* Goal
  * Load and use existing audio samples from file sources such as WAV or MP3 files -- probably from res/raw

* Motivation
  * No option for us to plug in and use the decoders for our own purposes
  * We have to decode PCM from audio files manually

* Digital Audio Terms
  * PCM (pulse-code modulation)
    * The simplest way to turn a physical audio signal into numbers -- array of numbers where each number
  * Sampling rate
    * How many samples per second your digital sound has
    * The more it has, the better sound quality you generally get
    * Usually 22050, 44100 and 48000 Hz (samples per seconds)
  * Resolution/sample size/bits per sample
    * Define the size and format of each number used to represent the amplitude
      * By using a 8 bit integer, you can only represent 256 levels of amplitude
        * Waveform will be simplified into 256 discrete levels
      * By using a 16 bit integer, waveform will be simplified into (2 ** 16) discrete levels
      * Other options are 24 bits, 32 bits (these are not supported on Android for now) and using float numbers
  * Channels
    * Mono (1 channel) or Stereo (2 channels)
    * Any greater number not supported on Android
    * If you want to have stereo audio, you need to have a separate PCM array per each channel (*)
  * Example
    * Say you need a buffer to keep 5 seconds of 44100 Hz stereo 16-bit linear PCM data
      * 5 sec * 44100 samples per sec * 2 bytes per sample * 2 channels = 882,000 bytes
  
* WAV File Format
  * Scenario
    * Take an InputStream that provides raw bytes from a WAV file and load PCM data from it
    * Push raw PCM data to a correctly configured AudioTrack using **AudioTrack.write()**
  * WAV Analysis
    * A WAV file has a header chunk and a data chunk
      * Read the header chunk to know the format of the data
        * Sampling rate
        * Resolution
        * Use the header information to make sure the format is supported
          * WAV can encapsulate a multitude of formats and we won’t support all of them
  * Parser Example
  ```java
      private static final String RIFF_HEADER = "RIFF";
      private static final String WAVE_HEADER = "WAVE";
      private static final String FMT_HEADER = "fmt ";
      private static final String DATA_HEADER = "data";
      private static final int HEADER_SIZE = 44;
      private static final String CHARSET = "ASCII";
 
      public static WavInfo readHeader(InputStream wavStream) throws IOException, DecoderException {
          ByteBuffer buffer = ByteBuffer.allocate(HEADER_SIZE);
          buffer.order(ByteOrder.LITTLE_ENDIAN);
          wavStream.read(buffer.array(), buffer.arrayOffset(), buffer.capacity());
 
          buffer.rewind();
          buffer.position(buffer.position() + 20);
          int format = buffer.getShort();
          checkFormat(format == 1, "Unsupported encoding: " + format); // 1 means Linear PCM
          int channels = buffer.getShort();
          checkFormat(channels == 1 || channels == 2, "Unsupported channels: " + channels);
          int rate = buffer.getInt();
          checkFormat(rate <= 48000 && rate >= 11025, "Unsupported rate: " + rate);
          buffer.position(buffer.position() + 6);
          int bits = buffer.getShort();
          checkFormat(bits == 16, "Unsupported bits: " + bits);
          int dataSize = 0;
          while (buffer.getInt() != 0x61746164) { // "data" marker
              Log.d(TAG, "Skipping non-data chunk");
              int size = buffer.getInt();
              wavStream.skip(size);
              buffer.rewind();
              wavStream.read(buffer.array(), buffer.arrayOffset(), 8);
              buffer.rewind();
          } 
          dataSize = buffer.getInt();
          checkFormat(dataSize > 0, "wrong datasize: " + dataSize);
          return new WavInfo(new FormatSpec(rate, channels == 2), dataSize);
      }
  ``` 
  * Convert WAV to PCM
  ```java
    public static byte[] readWavPcm(WavInfo info, InputStream stream) throws IOException {
        byte[] data = new byte[info.getDataSize()];
        stream.read(data, 0, data.length);
        return data;
    }
  ```  
  
#### Reference
[1] http://mindtherobot.com/blog/580/android-audio-play-a-wav-file-on-an-audiotrack/  