Source: [Android Developer Docs](https://developer.android.com/guide/components/processes-and-threads.html?hl=en)
### Importance hierarchy of processes
* foreground process (前景處理程序)
  * 使用者正與 process 的 Activity 互動
    * Activity.onResume()
  * Process 的 Service 正在前景執行中
    * Service.startForeground()
  * Process 的 Service 正在執行本身的其中一個 life-cycle callback
    * Service.onCreate(), Service.onStart(), or Service.onDestroy()
  * Process 的 BroadcastReceiver 正在執行本身的 BroadcastReceiver.onReceive()
* visible process (可見處理程序)
  * Process 的 Activity 不在前景中，但使用者仍可看見 --onPause()
    * 前景 Activity 啟動的對話方塊允許在它身後看見先前的 Activity -- visible
  * Process 的 Service 已繫結至可見 (或前景) Activity -- Service.startForeground()
* service process (服務處理程序)
  * 正在執行已使用 startService() 方法啟動的服務處理程序
  * 跑太久會被降低重要性 -- 避免有 memory leak 的 service 吃光所有資源
* cached process (空白處理程序)
  * 存在唯一的目的是將其用於快取，以改善下次執行時所需的啟動時間。
  * 系統通常會終止這些處理程序，以平衡處理程序快取與底層核心快取之間的整體系統資源。

### UI Thread
* When an app is launched, system creates a thread of execution for the application -- main thread a.k.a. UI thread
  * In charge of dispatching events to the appropriate user interface widgets
  * The thread in which your application interacts with components from the Android UI toolkit
  * 舉例：
  * <pre> user touches a Button -> app's UI thread dispatches the touch event to the Button ->
     Button sets itself to the pressed state -> Button posts an invalidate request to the event queue ->
     UI thread dequeues the request from event queue -> UI thread notifies the widget that it should redraw itself 
    </pre>
  * 注意事項：
    * Do not block the UI thread
    * Do not access the Android UI toolkit from outside the UI thread
### Worker threads
* If you have operations to perform that are not instantaneous -- heavy operations such as I/O
  * Make sure to do them in separate threads -- "background" or "worker" threads
* 舉例 (從個別執行緒下載圖片並顯示在 ImageView )：
* <pre> public void onClick(View v) {
    new Thread(new Runnable() {
        public void run() {
            Bitmap b = loadImageFromNetwork("http://example.com/image.png");
            mImageView.setImageBitmap(b); // we can only change UI in UI thread!!
        }
    }).start();
  } 
</pre>

* 為修正這個問題，Android 提供數種可從其他執行緒存取 UI 執行緒的方法。 以下是可協助修正此問題的方法清單：
  * Activity.runOnUiThread(Runnable)
  * View.post(Runnable)
  * View.postDelayed(Runnable, long)
* 舉例：
* <pre> public void onClick(View v) {
    new Thread(new Runnable() {
        public void run() {
            final Bitmap bitmap = loadImageFromNetwork("http://example.com/image.png");
            mImageView.post(new Runnable() {
                public void run() {
                    mImageView.setImageBitmap(bitmap);
                }
            });
        }
    }).start();
  } </pre>

* 如要利用工作者執行緒處理更複雜的互動，可能要考慮在工作者執行緒中使用 Handler，以處理從 UI 執行緒傳送的訊息 
* 最佳解決方案也許是擴充 AsyncTask 類別，將必須與 UI 互動的工作者執行緒工作執行簡化
* 舉例：
* <pre> public void onClick(View v) {
    new DownloadImageTask().execute("http://example.com/image.png");
   }
   private class DownloadImageTask extends AsyncTask<String, Void, Bitmap> {
      protected Bitmap doInBackground(String... urls) {
         return loadImageFromNetwork(urls[0]);
      }
      protected void onPostExecute(Bitmap result) {
         mImageView.setImageBitmap(result);
      }
   }
</pre>

* 說明：
  * 使用泛型來指定參數類型、進度值以及工作的最終值
  * doInBackground() 方法會在工作者執行緒中自動執行
  * doInBackground() 傳回的值會傳送至 onPostExecute() 
  * onPreExecute()、onPostExecute() 和 onProgressUpdate() 全都是透過 UI 執行緒呼叫
  * 可用 doInBackground() 呼叫 publishProgress()，以便透過 UI 執行緒執行 onProgressUpdate()
  * 可以從任何執行緒隨時取消工作

