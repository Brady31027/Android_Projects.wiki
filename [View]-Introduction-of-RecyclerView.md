### Terms
* Adapter
  * Providing views that represent items in a data set
* Position
  * The position of a data item within an Adapter
* Index
  * The index of an attached child view as used in a call to getChildAt(int)
  * Contrast with Position // why contrast with ?
* Binding
  * The process of preparing a child view to display data corresponding to a position within the adapter
* Recycle (view)
  * A view previously used to display data for a specific adapter position
  * May be placed in a cache for later reuse to display the same type of data again later
* Scrap (view)
  * A child view that has entered into a temporarily detached state during layout
  * Scrap views may be reused without becoming fully detached from the parent RecyclerView
* Dirty (view)
  * A child view that must be rebound by the adapter before being displayed  
  
### Positions in RecyclerView
* RecyclerView introduces an additional level of abstraction between the **RecyclerView.Adapter** and **RecyclerView.LayoutManager** to be able to detect data set changes in batches during a layout calculation
  * This saves LayoutManager from tracking adapter changes to calculate animations
  * It also helps with performance because all view bindings happen at the same time and unnecessary bindings are avoided
* Two types of position are needed
  * Layout position
    * Position of an item in the latest layout calculation
    * This is the position from the LayoutManager's perspective
  * Adapter position
    * Position of an item in the adapter
    * This is the position from the Adapter's perspective
  
### Dynamic View Structure
* The overall container for your dynamic user interface is a RecyclerView object
  * Add this object to your activity's or fragment's layout
* RecyclerView fills itself with smaller views representing the individual items
  * RecyclerView uses the layout manager you provide to arrange the items
    * LinearLayoutManager, GridLayoutManager or implement your own
* Individual items are represented by view holder objects
  * Instances of the class you define by extending RecyclerView.ViewHolder
  * Each view holder is in charge of displaying a single item, and has its own view
* RecyclerView creates only as many view holders as are needed to display the on-screen portion
  * Might plus a few extra
* View holder objects are managed by an adapter
  * Created by extending the RecyclerView.Adapter abstract class
  * Adapter binds the view holders to their data -- onBindViewHolder()
    * Use the view holder's position to determine what the contents should be

### RecyclerView Workflow
* Project
  * Use a RecyclerView to manage a simple list of text items, such as a list of names.
* Procedure
  * Set up the RecyclerView in activity's onCreate() method
  * Bind the layout
  * ```java
     myRecyclerView = (RecyclerView) findViewById(R.id.myrecyclerview);
    ```
    * The layout also specifies which layout manager the RecyclerView uses
    * You can dynamically set or change the RecyclerView layout by calling RecyclerView.setLayoutManager() at run time
  * Create an adapter
  * ```java
     myAdapter = new CustomAdapter(myDataSet);
    ```
    * For performance reasons, separate the logic that updates your list's data from the logic that manages the layouts and assigns the data to them
  * Attach the adapter to the RecyclerView
  * ```java
     myRecyclerView.setAdapter(myAdapter);
    ```
    * The RecyclerView calls the adapter to create any necessary view holders
      * Each view holder displays one item's data
  * The adapter class's definition specifies which class it uses as its view holder
  * ```java
     public class CustomAdapter extends RecyclerView.Adapter<CustomViewHolder>
    ```
  * Construct view holder in the adapter's onCreateViewHolder() method
    * Typically set the view by inflating an XML layout file
    * ```java
        // Inflate the view for this view holder
        View thisItemsView = myInflater.inflate(R.layout.list_item_layout, parent, false);
        // Call the view holder's constructor, and pass the view to it;
        // return that new view holder
        return new CustomViewHolder(thisItemsView);
      ```
  * Binds the view holder to its data by calling the adapter's onBindViewHolder() method
    * Passing the view holder's position in the RecyclerView to fetch the appropriate data
    * ```java
        @Override
        public void onBindViewHolder(CustomViewHolder holder, int position) {
            // Find out the data, based on this view holder's position
            String thisItemsName = myNameList.get(position);
            holder.nameTextView.setText(thisItemsName);
        }
      ```
### Public APIs

|  Function Signature | Note |
|-------------|---------------|
| void addFocusables(ArrayList<View> views, int direction, int focusableMode) | Adds any focusable views that are descendants of this view to views |
| void addItemDecoration(RecyclerView.ItemDecoration decor) | Add an RecyclerView.ItemDecoration to this RecyclerView | 
| void addItemDecoration(RecyclerView.ItemDecoration decor, int index) | Add an RecyclerView.ItemDecoration to this RecyclerView | 
| void addOnChildAttachStateChangeListener(...) | Register a listener that will be notified whenever a child view is attached to or detached from RecyclerView |
| void clearOnChildAttachStateChangeListeners() | Removes all listeners that were added via addOnChildAttachStateChangeListener | 
| void addOnItemTouchListener(...)| Add an RecyclerView.OnItemTouchListener to intercept touch events before they are dispatched to child views | 
| void addOnScrollListener(...) | Add a listener that will be notified of any changes in scroll state or position | 
| void clearOnScrollListeners()| Remove all secondary listener that were notified of any changes in scroll state or position | 
| int computeHorizontalScrollExtent() | Compute the horizontal extent of the horizontal scrollbar's thumb within the horizontal range | 
| int computeHorizontalScrollOffset() | Compute the horizontal offset of the horizontal scrollbar's thumb within the horizontal range | 
| int computeHorizontalScrollRange() | Compute the horizontal range that the horizontal scrollbar represents |
| int computeVerticalScrollExtent() | Compute the vertical extent of the vertical scrollbar's thumb within the vertical range |
| int computeVerticalScrollOffset() | Compute the vertical offset of the vertical scrollbar's thumb within the vertical range |
| int computeVerticalScrollRange() | Compute the vertical range that the vertical scrollbar represents |
| boolean dispatchNestedFling(float velocityX, float velocityY, boolean consumed) | Dispatch a fling to a nested scrolling parent |
| boolean dispatchNestedPreFling(float velocityX, float velocityY) | Dispatch a fling to a nested scrolling parent before it is processed by this view |
| boolean dispatchNestedPreScroll(int dx, int dy, int[] consumed, int[] offsetInWindow) | Dispatch one step of a nested scroll in progress before this view consumes any portion of it |
| boolean dispatchNestedScroll(int dxConsumed, int dyConsumed, int dxUnconsumed, int dyUnconsumed, int[] offsetInWindow) | Dispatch one step of a nested scroll in progress |
| void draw(Canvas c) | Manually render this view (and all of its children) to the given Canvas |
| boolean drawChild(Canvas canvas, View child, long drawingTime) | Draw one child of this View Group |
| View findChildViewUnder(float x, float y) | Find the topmost view under the given point |
| View findContainingItemView(View view) | Traverses the ancestors of the given view and returns the item view that contains it and also a direct child of the RecyclerView |
| RecyclerView.ViewHolder findContainingViewHolder(View view) | Returns the ViewHolder that contains the given view |
| RecyclerView.ViewHolder findViewHolderForAdapterPosition(int position) | Return the ViewHolder for the item in the given position of the data set |
| RecyclerView.ViewHolder findViewHolderForItemId(long id) | Return the ViewHolder for the item with the given id |
| RecyclerView.ViewHolder findViewHolderForLayoutPosition(int position) | Return the ViewHolder for the item in the given position of the data set as of the latest layout pass |
| boolean fling(int velocityX, int velocityY) | Begin a standard fling with an initial velocity along each axis in pixels per second |
| View focusSearch(View focused, int direction) | Since RecyclerView is a collection ViewGroup that includes virtual children (items that are in the Adapter but not visible in the UI), it employs a more involved focus search strategy that differs from other ViewGroups |
| ViewGroup.LayoutParams generateLayoutParams(AttributeSet attrs) | Returns a new set of layout parameters based on the supplied attributes set |
| Adapter getAdapter() | Retrieves the previously set adapter or null if no adapter is set |
| int getBaseline() | Return the offset of the RecyclerView's text baseline from its top boundary |
| int getChildAdapterPosition(View child) | Return the adapter position that the given child view corresponds to |
| long getChildItemId(View child) | Return the stable item id that the given child view corresponds to |
| int getChildLayoutPosition(View child) | Return the adapter position of the given child view as of the latest completed layout pass |
| RecyclerView.ViewHolder getChildViewHolder(View child) | Retrieve the RecyclerView.ViewHolder for the given child view |
| boolean getClipToPadding() | Returns whether this RecyclerView will clip its children to its padding, and resize (but not clip) any EdgeEffect to the padded region, if padding is present |
| RecyclerViewAccessibilityDelegate getCompatAccessibilityDelegate() | Returns the accessibility delegate compatibility implementation used by the RecyclerView |
| void getDecoratedBoundsWithMargins(View view, Rect outBounds) | Returns the bounds of the view including its decoration and margins |
| RecyclerView.ItemAnimator getItemAnimator() | Gets the current ItemAnimator for this RecyclerView |
| RecyclerView.ItemDecoration getItemDecorationAt(int index) | Returns an RecyclerView.ItemDecoration previously added to this RecyclerView |
| RecyclerView.LayoutManager getLayoutManager() | Return the RecyclerView.LayoutManager currently responsible for layout policy for this RecyclerView |
| int getMaxFlingVelocity() | Returns the maximum fling velocity used by this RecyclerView |
| int getMinFlingVelocity() | Returns the minimum velocity to start a fling |
| RecyclerView.OnFlingListener getOnFlingListener() | Get the current RecyclerView.OnFlingListener from this RecyclerView |
| boolean getPreserveFocusAfterLayout() | Returns true if the RecyclerView should attempt to preserve currently focused Adapter Item's focus |
| RecyclerView.RecycledViewPool getRecycledViewPool() | Retrieve this RecyclerView's RecyclerView.RecycledViewPool |
| int getScrollState() | Return the current scrolling state of the RecyclerView |
| boolean hasNestedScrollingParent() | Returns true if this view has a nested scrolling parent |
| boolean hasPendingAdapterUpdates() | Returns whether there are pending adapter updates which are not yet applied to the layout |
| void invalidateItemDecorations() | Invalidates all ItemDecorations |
| boolean isAnimating() | Returns true if RecyclerView is currently running some animations |
| boolean isAttachedToWindow() | Returns true if RecyclerView is attached to window |
| boolean isComputingLayout() | Returns whether RecyclerView is currently computing a layout |
| boolean isLayoutFrozen() | Returns true if layout and scroll are frozen |
| boolean isNestedScrollingEnabled() | Returns true if nested scrolling is enabled for this view |
| void offsetChildrenHorizontal(int dx) | Offset the bounds of all child views by dx pixels |
| void offsetChildrenVertical(int dy) | Offset the bounds of all child views by dy pixels |
| void onChildAttachedToWindow(View child) | Called when an item view is attached to this RecyclerView |
| void onChildDetachedFromWindow(View child) | Called when an item view is detached from this RecyclerView |
| void onDraw(Canvas c) | Implement this to do your drawing |
| boolean onGenericMotionEvent(MotionEvent event) | Implement this method to handle generic motion events |
| boolean onInterceptTouchEvent(MotionEvent e) | Implement this method to intercept all touch screen motion events |
| void onScrollStateChanged(int state) | Called when the scroll state of this RecyclerView changes |
| void onScrolled(int dx, int dy) | Called when the scroll position of this RecyclerView changes |
| boolean onTouchEvent(MotionEvent e) | Implement this method to handle touch screen motion events |
| void removeItemDecoration(RecyclerView.ItemDecoration decor) | Remove an RecyclerView.ItemDecoration from this RecyclerView |
| void removeOnChildAttachStateChangeListener(...) | Removes the provided listener from child attached state listeners list |
| void removeOnItemTouchListener(...) | Remove an RecyclerView.OnItemTouchListener |
| void removeOnScrollListener(...) | Remove a listener that was notified of any changes in scroll state or position |
| void requestChildFocus(View child, View focused) | Called when a child of this parent wants focus |
| boolean requestChildRectangleOnScreen(View child, Rect rect, boolean immediate) | Called when a child of this group wants a particular rectangle to be positioned onto the screen |
| void requestDisallowInterceptTouchEvent(boolean disallowIntercept) | Called when a child does not want this parent and its ancestors to intercept touch events with onInterceptTouchEvent(MotionEvent) |
| void requestLayout() | Call this when something has changed which has invalidated the layout of this view |
| void scrollBy(int x, int y) | Move the scrolled position of your view |
| void scrollTo(int x, int y) | Set the scrolled position of your view |
| void scrollToPosition(int position) | Convenience method to scroll to a certain position |
| void sendAccessibilityEventUnchecked(AccessibilityEvent event) | This method behaves exactly as sendAccessibilityEvent(int) but takes as an argument an empty AccessibilityEvent and does not perform a check whether accessibility is enabled |
| void setAccessibilityDelegateCompat(RecyclerViewAccessibilityDelegate accessibilityDelegate) | Sets the accessibility delegate compatibility implementation used by RecyclerView |
| void setAdapter(Adapter adapter) | Set a new adapter to provide child views on demand |
| void setChildDrawingOrderCallback(RecyclerView.ChildDrawingOrderCallback childDrawingOrderCallback) | Sets the RecyclerView.ChildDrawingOrderCallback to be used for drawing children |
| void setClipToPadding(boolean clipToPadding) | Sets whether this ViewGroup will clip its children to its padding and resize (but not clip) any EdgeEffect to the padded region, if padding is present |
| void setHasFixedSize(boolean hasFixedSize) | RecyclerView can perform several optimizations if it can know in advance that RecyclerView's size is not affected by the adapter contents |
| void setItemAnimator(RecyclerView.ItemAnimator animator) | Sets the RecyclerView.ItemAnimator that will handle animations involving changes to the items in this RecyclerView |
| void setItemViewCacheSize(int size) | Set the number of offscreen views to retain before adding them to the potentially shared recycled view pool |
| void setLayoutFrozen(boolean frozen) | Enable or disable layout and scroll |
| void setLayoutManager(RecyclerView.LayoutManager layout) | Set the RecyclerView.LayoutManager that this RecyclerView will use |
| void setNestedScrollingEnabled(boolean enabled) | Enable or disable nested scrolling for this view |
| void setOnFlingListener(RecyclerView.OnFlingListener onFlingListener) | Set a RecyclerView.OnFlingListener for this RecyclerView |
| void setPreserveFocusAfterLayout(boolean preserveFocusAfterLayout) | Set whether the RecyclerView should try to keep the same Item focused after a layout calculation or not |
| void setRecycledViewPool(RecyclerView.RecycledViewPool pool) | Recycled view pools allow multiple RecyclerViews to share a common pool of scrap views |
| void setRecyclerListener(RecyclerView.RecyclerListener listener) | Register a listener that will be notified whenever a child view is recycled |
| void setScrollingTouchSlop(int slopConstant) | Configure the scrolling touch slop for a specific use case |
| void setViewCacheExtension(RecyclerView.ViewCacheExtension extension) | Sets a new RecyclerView.ViewCacheExtension to be used by the Recycler |
| void smoothScrollBy(int dx, int dy) | Animate a scroll by the given amount of pixels along either axis |
| void smoothScrollBy(int dx, int dy, Interpolator interpolator) | Animate a scroll by the given amount of pixels along either axis |
| void smoothScrollToPosition(int position) | Starts a smooth scroll to an adapter position |
| boolean startNestedScroll(int axes) | Begin a nestable scroll operation along the given axes |
| void stopNestedScroll() | Stop a nested scroll in progress |
| void stopScroll() | Stop any current scroll in progress, such as one started by smoothScrollBy(int, int), fling(int, int) or a touch-initiated fling |
| void swapAdapter(Adapter adapter, boolean removeAndRecycleExistingViews) | Swaps the current adapter with the provided one |
  
### References  
[1] https://developer.android.com/reference/android/support/v7/widget/RecyclerView.html    
[2] https://developer.android.com/guide/topics/ui/layout/recyclerview.html   
[3] https://developer.android.com/samples/RecyclerView/src/com.example.android.recyclerview/MainActivity.html   
[4] https://developer.android.com/samples/RecyclerView/src/com.example.android.recyclerview/CustomAdapter.html  
[5] https://developer.android.com/samples/RecyclerView/src/com.example.android.recyclerview/RecyclerViewFragment.html  
[6] https://www.youtube.com/watch?v=LqBlYJTfLP4  
