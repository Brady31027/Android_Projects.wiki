[ Flow ] 
* Use HttpURLConnection to create a connection
* Use InputStream to read data from the connection
  * Can leverage bufferReader
* Use OutputStream to write contents to external file

[ Create Connection ]
* HttpURLConnection v.s. HttpClient
  * HttpURLConnection 是 Java 原生的套件 (java.net)
  * HttpClient 是 apache 的東西 (org.apache.http)
  * HttpURLConneciton 相對 lightweight，且不須任何前置作業
  * 目前 Android HTTP connection 以 HttpURLConnection 為主流
  * Example:
  * <pre>
    URL url = new URL("https://www.google.com");
    HttpURLConnection conn = (HttpURLConnection) url.openConnection(); // return type of openConnection is "URLConnection"
    conn.setRequestMethod("POST"); // optional, could use "GET" as well
    if (conn.getResponseCode() == HttpsURLConnection.HTTP_OK) {
        ... // read data from connection
        conn.disconnect();
    }
  </pre> 

[Read Data from Connection]
* Use InputStream
* Example
* <pre>
  InputStream in = conn.getInputStream();
  byte[] data = new byte[1024];
  int size = 0;
  while ((size = in.read(data)) != -1 ) {
      // size stands for the size of data being read, -1 means error
      String str = new String(data, 0, size); // convert to string for whatever you want
  }
</pre> 

* Leverage BufferReader
* <pre>
  InputStream in = conn.getInputStream();
  BufferReader bufReader = new BufferReader( new InputStreamReader(in) );
  String tmpStr;
  StringBuffer stringBuf = new StringBuffer();
  while (( tmpStr = bufReader.readLine()) != null) {
    stringBuf.append( tmpStr );
  }
  bufReader.close();
  inputStream.close();
  String str = StringBuf.toString();
</pre>

[OutputStream]
* With type FileOutputStream
* Take 1 argument -- File file
* Example:
* <pre>
    URL url = new URL("https://www.google.com/logo.png");
    FileOutputStream outputStram = null;
    File file = new File( 
              Environment.getExternalStoragePublicDirectory(
                  Environment.DIRECTORY_PICTURES).getAbsolutePath() +
                  "/" + Uri.parse(url).getLastPathSegment());
    // check path
    Log.d("TAG", file.getAbsolutePaht()); // should be /storage/sdcard0/Pictures/logo.png
    outputStream = new FileOutputStream( file );
    InputStream in = conn.getInputStream();
    byte[] data = new byte[1024];
    int size = 0;
    while ((size = in.read(data)) != -1 ) {
        outputStream .write(buffer, 0, size);
    }
  </pre>