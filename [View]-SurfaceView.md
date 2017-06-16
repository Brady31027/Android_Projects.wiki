### Why SurfaceView
* Views will call invalidate() -> onDraw() to update the frame based on vsync peroid
  * SurfaceView has a different call path which is good for apps with frequent frame updating
* SurfaceView renders frames in another thread ( renderthread? ) thus it won't block the UI thread
* SurfaceView has underlying multiple buffers. i.e. double buffer/ triple buffer

### How to use SurfaceView
* Extends SurfaceView and implements SurfaceHolder.Callback interface
```java
  public class YourSurfaceView extends SurfaceView implements SurfaceHolder.Callback
```  
* Implement three necessary SurfaceHolder interfaces
```java 
  surfaceCreated(SurfaceHolder holder);
  surfaceChanged(SurfaceHolder holder, int format, int width, int height);
  surfaceDestroyed(SurfaceHolder holder);
```  
* Usually, we create a new thread (say, drawThread) inside surfaceCreated
  * drawThread is basically a while loop, continuously renders with being controlled by a flag 
  * During rendering, we use SurfaceHolder.lockCanvas to get a canvas for rendering
  * After rendering, we use SurfaceHolder.unlockCanvasAndPost to notify the next stage
* Remember to change the loop flag to false in surfaceDestroyed()
  
### Example
```java
public class MSurface extends SurfaceView implements SurfaceHolder.Callback {

    public MSurface(Context context) {
        super(context);
        getHolder().addCallback(this);
    }

    @Override
    protected void onDraw(Canvas canvas) {
        super.onDraw(canvas);
        Bitmap icon = BitmapFactory.decodeResource(getResources(),R.drawable.icon);
        canvas.drawColor(Color.BLACK);
        canvas.drawBitmap(icon, 10, 10, new Paint());        
    }

    @Override
    public void surfaceChanged(SurfaceHolder holder, int format, int width, int height) {
        // TODO Auto-generated method stub
    }

    @Override
    public void surfaceCreated(SurfaceHolder holder) {
        Canvas canvas = null;
        try {
            canvas = holder.lockCanvas(null);
            synchronized (holder) {
                onDraw(canvas);
            }
        } catch (Exception e) {
            e.printStackTrace();
        } finally {
            if (canvas != null) {
                holder.unlockCanvasAndPost(canvas);
            }
        }
    }

    @Override
    public void surfaceDestroyed(SurfaceHolder holder) {
        // TODO Auto-generated method stub

    }
}
```


