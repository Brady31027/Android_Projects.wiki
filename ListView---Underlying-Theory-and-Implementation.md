* ### 繼承關係
<pre>
              View
               |
            ViewGroup
               |
           AdapterView
               |
           AbsListView
            /      \
        ListView   GridView
</pre>

* 淺談 Adapter

ListView 用來顯示大量數據，但是 ListView 本身只負責 "顯示" 和 "互動 (EventListener)"，並不關心 data 來自何方。  
Adapter 是 ListView 和 data 間的橋梁 -- Adapter 負責存取 data (e.g. sqlite, array, set, hash...etc)。  
Adapter 是一個 interface，底層實作根據需求可以是 ArrayAdapter、CursorAdapter、或是 BaseAdapter。  
  
Figure 1. [reference](http://blog.csdn.net/guolin_blog/article/details/44996879)

![Image of Adapter](http://img.blog.csdn.net/20150719202924532?watermark/2/text/aHR0cDovL2Jsb2cuY3Nkbi5uZXQv/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70/gravity/SouthEast)

* ### 淺談 RecycleBin  

RecycleBin 的目的是在大量資料灌進來的時候，framework 不會開出所有的 view，造成 OOM。  
An inner class of AbsListView。-- [source](http://androidxref.com/7.1.1_r6/xref/frameworks/base/core/java/android/widget/AbsListView.java#6557)  
註解說明  
<pre>
/** 
 * The RecycleBin facilitates reuse of views across layouts. The RecycleBin 
 * has two levels of storage: ActiveViews and ScrapViews. ActiveViews are 
 * those views which were onscreen at the start of a layout. By 
 * construction, they are displaying current information. At the end of 
 * layout, all views in ActiveViews are demoted to ScrapViews. ScrapViews 
 * are old views that could potentially be used by the adapter to avoid 
 * allocating views unnecessarily. 
 */
</pre>
  
幾個 function 說明:
  *  void fillActiveViews(int childCount, int firstActivePosition)
     * Fill ActiveViews with all of the children of the AbsListView
     * 將 ListView 中的指定元素存到 mActiveViews 中
  *  View getActiveView(int position)
     * Get the view corresponding to the specified position
     * This view will be removed from mActiveViews if it is found
     * 和 fillActiveViews()是相反的，用於從 mActiveViews 中獲取 View
     * mActiveViews 中的 View 不能重複使用 -- get 到就 remove
  *  void addScrapView(View scrap)
     * Put a view into the ScapViews list. These views are un-ordered.
     * 例如某個 View 移出螢幕，就使用 addScrapView() 將這個 View 存到 mScrapViews 和 mCurrentScrap
       * 若 mViewTypeCount == 1，丟到 mCurrentScrap[]
       * 若 mViewTypeCount != 1，丟到 mScrapViews[]
  *  View getScrapView(int position) 
     * Return a view from the ScrapViews collection. These are un-ordered
     * 直接從 mCurrentScrap[] 尾部取一個 scrap view 並回傳 
  *  public void setViewTypeCount(int viewTypeCount)
     * Adapter 可以 override getViewTypeCount() 来表示 ListView 中有幾種類型的 data
     * setViewTypeCount()方法的作用就是為每種類型的 data 單獨啟用一個 RecycleBin

* ### (List)View Traversal
  * Figure 2 -- [reference](http://blog.csdn.net/androiddevelop/article/details/8547077)  
    ![Image of ListView view traversal](http://img.my.csdn.net/uploads/201301/27/1359294305_6777.png)
  * onMeasure() 用於測量 View 的大小
  * onLayout() 用於確定 View 的布局
  * onDraw() 用於將 View 畫到介面上
  * ListView 大部分 feature 都在 onLayout() 中進行，onMeasure() / onDraw() 和其他 Widget 比起來並沒有什麼特別
  * onLayout() [implementation](http://androidxref.com/7.1.1_r6/xref/frameworks/base/core/java/android/widget/AbsListView.java#2149) 
  *  <pre>
     @Override  
     protected void onLayout(boolean changed, int l, int t, int r, int b) {  
        super.onLayout(changed, l, t, r, b);  
        mInLayout = true;  
        if (changed) {  
              int childCount = getChildCount();  
              for (int i = 0; i < childCount; i++) {  
                  getChildAt(i).forceLayout();  
              }  
              mRecycler.markChildrenDirty();  
        }  
        layoutChildren();  
        mInLayout = false;  
     }  
    </pre> 
   
    * 若 changed == true，表示所有子布局(child views) 都重畫(forceLayout)  
 
    * <pre>  
         mPrivateFlags |= PFLAG_FORCE_LAYOUT;
         mPrivateFlags |= PFLAG_INVALIDATED;
      </pre>    
    * layoutChildren() 用於 re-layout -- implementation 在 [ListView.java](http://androidxref.com/7.1.1_r6/xref/frameworks/base/core/java/android/widget/ListView.java#1542)  

    * <pre>  
        @Override  
        protected void layoutChildren() {  
              ...
        try {  
            super.layoutChildren();    
            invalidate();  
            ...
            int childCount = getChildCount();  
            ...
            boolean dataChanged = mDataChanged;  
            if (dataChanged) {  
                handleDataChanged();  
            }  
            ...
            // 把所有child view 家到 RecycleBin
            // dataChanged -> 放到 scrapViews[]
            // !dataChanged -> 放到 activeViews[]
            // dataChanged 只有在 data source 改變的情况下才會變 true
            final int firstPosition = mFirstPosition;  
            final RecycleBin recycleBin = mRecycler;  
  
            // Don't put header or footer views into the Recycler. Those are already cached in mHeaderViews
            if (dataChanged) {  
                for (int i = 0; i < childCount; i++) {  
                   recycleBin.addScrapView(getChildAt(i), firstPosition+i);  
                }  
           } else {  
                recycleBin.fillActiveViews(childCount, firstPosition);  
           }  
           ...
  
           // Clear out old views  
           detachAllViewsFromParent();  
           recycleBin.removeSkippedScrap();  
  
           switch (mLayoutMode) {    
              ...  
              default:  
              if (childCount == 0) {  // first layout
                  if (!mStackFromBottom) {  
                      final int position = lookForSelectablePosition(0, true);  
                      setSelectedPositionInt(position);  
                      sel = fillFromTop(childrenTop);  
                  } else {  
                      final int position = lookForSelectablePosition(mItemCount - 1, false);  
                      setSelectedPositionInt(position);  
                      sel = fillUp(mItemCount - 1, childrenBottom);  
                  }  
              } else {   // ! first layout
                  if (mSelectedPosition >= 0 && mSelectedPosition < mItemCount) {  
                      sel = fillSpecific(mSelectedPosition, oldSel == null ? childrenTop : oldSel.getTop());  
                  } else if (mFirstPosition < mItemCount) {  
                      sel = fillSpecific(mFirstPosition, oldFirst == null ? childrenTop : oldFirst.getTop());  
                  } else {  
                      sel = fillSpecific(0, childrenTop);  
                  }  
              }  
              break;  
          }  
  
          // Flush any cached views that did not get reused above  
          recycleBin.scrapActiveViews();  
          ...
          invokeOnItemScrollListener();  
      } ...
      </pre>  
  * For the First Time Layout
  * <pre>  
       private View fillFromTop(int nextTop) {  
          mFirstPosition = Math.min(mFirstPosition, mSelectedPosition);  
          mFirstPosition = Math.min(mFirstPosition, mItemCount - 1);  
          if (mFirstPosition < 0) {  
             mFirstPosition = 0;  
          }  
         return fillDown(mFirstPosition, nextTop);  
       } 
    </pre>  
    * fillFromTop() 會轉 call fillDown()   
  * <pre>  
       private View fillDown(int pos, int nextTop) {  
          View selectedView = null;  
          int end = (getBottom() - getTop()) - mListPadding.bottom;  
          while (nextTop < end && pos < mItemCount) {  
             // is this the selected item?  
             boolean selected = pos == mSelectedPosition;  
             View child = makeAndAddView(pos, nextTop, true, mListPadding.left, selected);  
             nextTop = child.getBottom() + mDividerHeight;  
             if (selected) {  
                selectedView = child;  
             }  
             pos++;  
          }  
          return selectedView;  
       } 
    </pre>  

    * 每次 while loop，pos 都會加1，nextTop 也會增加，當 nextTop > end，就表示 view 已經超過螢幕
    * 若 pos >= mItemCount，就表示 Adapter 中的元素都 traverse 完了
    * 上面兩種條件都會跳出 while loop  
    * 每次 loop 都會 call 到 makeAndAddView()
    * <pre>  
        private View makeAndAddView(int position, int y, boolean flow, int childrenLeft, boolean selected) {  
            View child;  
            if (!mDataChanged) {  
               // Try to use an exsiting view for this position  
               child = mRecycler.getActiveView(position);  
               if (child != null) {   
                   setupChild(child, position, y, flow, childrenLeft, selected, true);  
                   return child;  
               }  
            }  // ! mDataChanged
            // Make a new view for this position, or convert an unused view if possible  
            child = obtainView(position, mIsScrap);  
            setupChild(child, position, y, flow, childrenLeft, selected, mIsScrap[0]);  
            return child;  
       } 
      </pre>     
    * 第一次 Layout 時 getActiveView() 會回傳 null，往下走到 obtainView()
    * <pre>  
        View obtainView(int position, boolean[] isScrap) {  
           isScrap[0] = false;  
           View scrapView;  
           scrapView = mRecycler.getScrapView(position);  
           View child;  
           if (scrapView != null) {  
             child = mAdapter.getView(position, scrapView, this);  
             if (child != scrapView) {  
                mRecycler.addScrapView(scrapView);  
                if (mCacheColorHint != 0) {  
                   child.setDrawingCacheBackgroundColor(mCacheColorHint);  
                } // mCacheColorHint  
             } else {  // child == scrapView
                isScrap[0] = true;  
                dispatchFinishTemporaryDetach(child);  
             }  
          } else { // scrapView == null  
            child = mAdapter.getView(position, null, this);  
            if (mCacheColorHint != 0) {  
                child.setDrawingCacheBackgroundColor(mCacheColorHint);  
            }  
          }  
         return child;  
       } 
      </pre>  
      *  第一次 Layout scrapView 也是 null，會走到 mAdapter.getView() 做 View.inflate();
      *  換句話說，第一次 Layout，所有的 View 都是 LayoutInflater 的 inflate() 動態開出來的

    * For the Second Time Layout and Afterwards  
      * @ protected void layoutChildren()
        * getChildCount() 回傳目前的 view count != 0，而是 ListView 中螢幕可以顯示的 View 數量
        * 因為 data source 沒有改變，所以 layoutChildren() 還是會 call fillActiveViews()
        * <pre> 
            if (dataChanged) {  
              for (int i = 0; i < childCount; i++) {  
                recycleBin.addScrapView(getChildAt(i));  
                  if (ViewDebug.TRACE_RECYCLER) {  
                      ViewDebug.trace(getChildAt(i), ViewDebug.RecyclerTraceType.MOVE_TO_SCRAP_HEAP, index, i);  
                  }  
              }  
           } else {  
              recycleBin.fillActiveViews(childCount, firstPosition);  
           }   
          </pre>  
        * 因为目前 ListView 中已經有 view 了，所以所有的 view 都會存到 RecycleBin 的 mActiveViews[]
        * detachAllViewsFromParent() 又把所有 ListView 中的 view 全部清掉
          * 保證第二次 Layout 不會產生一份重複的數據
          * restore 時因為是從 mActiveView[] 取 view，不用重新 inflate，因此不太傷 performance
        * 根據 mLayoutMode 的判斷
        * <pre>  
            default:  
               if (childCount == 0) {  
                   if (!mStackFromBottom) {  
                       final int position = lookForSelectablePosition(0, true);  
                       setSelectedPositionInt(position);  
                       sel = fillFromTop(childrenTop);  
                   } else {  // mStackFromBottom
                       final int position = lookForSelectablePosition(mItemCount - 1, false);  
                       setSelectedPositionInt(position);  
                       sel = fillUp(mItemCount - 1, childrenBottom);  
                   }  
               } else {  
                    if (mSelectedPosition >= 0 && mSelectedPosition < mItemCount) {  
                        sel = fillSpecific(mSelectedPosition, oldSel == null ? childrenTop : oldSel.getTop());  
                    } else if (mFirstPosition < mItemCount) {  
                        sel = fillSpecific(mFirstPosition, oldFirst == null ? childrenTop : oldFirst.getTop());  
                    } else {  
                        sel = fillSpecific(0, childrenTop);  
                    }  
               }  
               break;  
            }  
          </pre>  
           * mSelectedPosition 應 == -1
           * mFirstPosition < mItemCount 成立
             * mFirstPosition 初始為 0，只要 adapter有 data 就成立
             * 轉 call fillSpecific()
           * <pre>  
                private View fillSpecific(int position, int top) {  
                  boolean tempIsSelected = position == mSelectedPosition;  
                  View temp = makeAndAddView(position, top, true, mListPadding.left, tempIsSelected);  
                  // Possibly changed again in fillUp if we add rows above this one.  
                  mFirstPosition = position;  
                  View above;  
                  View below;  
                  final int dividerHeight = mDividerHeight;  
                  if (!mStackFromBottom) {  
                     above = fillUp(position - 1, temp.getTop() - dividerHeight);  
                     // This will correct for the top of the first view not touching the top of the list  
                     adjustViewsUpOrDown();  
                     below = fillDown(position + 1, temp.getBottom() + dividerHeight);  
                     int childCount = getChildCount();  
                     if (childCount > 0) {  
                       correctTooHigh(childCount);  
                     }  
                  } else {  // mStackFromBottom
                    below = fillDown(position + 1, temp.getBottom() + dividerHeight);  
                    // This will correct for the bottom of the last view not touching the bottom of the list  
                    adjustViewsUpOrDown();  
                    above = fillUp(position - 1, temp.getTop() - dividerHeight);  
                    int childCount = getChildCount();  
                    if (childCount > 0) {  
                       correctTooLow(childCount);  
                    }  
                 }  
                 if (tempIsSelected) {  
                    return temp;  
                 } else if (above != null) {  
                    return above;  
                 } else {  
                    return below;  
                 }  
             } 
             </pre>  
            * 和 fillUp()、fillDown()差不多，主要的區別在於 fillSpecific() 會先把指定的 view 載到螢幕上
            * 之後再載入指定的 view 往上或往下的其它 view
            * 因為傳入的 view 是 mFirstPosition，就是第一個 view，所以這裡基本就是 fillDown()
         * fillSpecific() 第二行又會 call 進 makeAndAddView()
         * <pre>  
             private View makeAndAddView(int position, int y, boolean flow, int childrenLeft, boolean selected) {  
                View child;  
                if (!mDataChanged) {  
                   // Try to use an exsiting view for this position  
                   child = mRecycler.getActiveView(position);  
                   if (child != null) {  
                     // Found it -- we're using an existing child. This just needs to be positioned  
                     setupChild(child, position, y, flow, childrenLeft, selected, true);  
                     return child;  
                   }  
                }  
                // Make a new view for this position, or convert an unused view if possible  
                child = obtainView(position, mIsScrap);  
                // This needs to be positioned and measured  
                setupChild(child, position, y, flow, childrenLeft, selected, mIsScrap[0]);  
                return child;  
           } 
           </pre>  
             * 這時 mRecycler.getActiveView() 就可以取到 view
               * 之前由 RecycleBin.fillActiveViews() 存入的
               * 不會 call 進 obtainView()，而是直接 call setupChild(..., true)
                  * setupChild()最後一個參數是 true，表示這個 view 之前被回收過
                  * 在 setupChild() 中有相對應的判斷
                    * final boolean needToMeasure = !recycled || updateChildSelected || child.isLayoutRequested(); 
           * 根據傳進 setupChild() 的參數判斷是否需要重新 measure
           * <pre>  
               if ((recycled && !p.forceAdd) || (p.recycledHeaderFooter &&  
                   p.viewType == AdapterView.ITEM_VIEW_TYPE_HEADER_OR_FOOTER)) {  
                     attachViewToParent(child, flowDown ? -1 : 0, p);  
               } else {  
                   p.forceAdd = false;  
                   if (p.viewType == AdapterView.ITEM_VIEW_TYPE_HEADER_OR_FOOTER) {  
                       p.recycledHeaderFooter = true;  
                   }  
                   addViewInLayout(child, flowDown ? -1 : 0, p, true);  
               }  
             </pre>  
            * 若需要重新 measure (如第一次 Layout)
              * addViewInLayout()
                * 向 ViewGroup 添加一個新的 view
            * 若不需重新 measure (如第二次 Layout)
              * attachViewToParent()
                * 將之前 detach 的 view 重新 attach 到 ViewGroup 上
                * 第二次 layout 時有 call 過 detachAllViewsFromParent()
                  * 所有的 view 都變成 detached，所以用 attachViewToParent() 重新 attach

