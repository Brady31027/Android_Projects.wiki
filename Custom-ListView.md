[Procedure]
* Create a new CustomAdapter class that extends from ArrayAdapter for Custom objects
* Override the constructor to save a reference to the context, layout, and data
* Override the getView() method
* Inflate the layout as a View object
* Get the particular Custom object using the position variable as your index
* Set the different components of the View object to display the data from that Custom object
* As you did with basic ListViews, instantiate your new adapter and pass with the following
  * Context
  * row.xml
  * myCustomArray
* Make the ListView use this adapter
* Return the View you've created

[Design the custom view xml]
* E.g. app/src/main/res/layout/custom_row.xml (inflate id: R.layout.custom_row)
* Example: [ github src](https://github.com/Brady31027/Android_Projects/blob/master/CustomListView/app/src/main/res/layout/custom_row.xml)

[Implement the custom list adapter]
* Example: [ github src](https://github.com/Brady31027/Android_Projects/blob/master/CustomListView/app/src/main/java/com/ojsb/customlistview/CustomListAdapter.java)
* Extends ArrayAdapter ( some people prefer to extend BaseAdapter -- [ptt](https://www.ptt.cc/bbs/AndroidDev/M.1413996267.A.CC8.html)  )
  * [ ArrayAdapter v.s. BaseAdapter ]
    * BaseAdapter is a generic adapter that allows you to do pretty much whatever you want
      * BaseAdapter is abstract, so you can't use it directly
      * You have to do a bit more coding yourself to get it work
    * ArrayAdapter is a more complete implementation that works well for data in arrays or ArrayLists
    * CursorAdapter that you should use if your data is in a Cursor
    * Both of ArrayAdapter and CursorAdapter extend BaseAdapter
    * Performance of each really depends on how you implement them
     
  * We use ArrayAdapter in our example:
  * <pre>
       class CustomListAdapter extends ArrayAdapter<String> { ... }
    </pre>
* 如果要帶給 List 的資訊很豐富，比方說有 title 和 subtitle，把 String 換成客製化的 class 也行
* Adapter class constructor
* <pre>
        public CustomListAdapter(Context context, String[] items) {
            super(context, R.layout.custom_row, items);
        }
  </pre>

* Override getView() function
*  <pre> 
      @Override
      public View getView(int position, View convertView, ViewGroup parent) { ... }
   </pre>

    * 第一個是我們的 item 到哪一個位置
    * 第二個是我們這個 item 所使用的 view
    * 第三個是我們 item 的 parent
  * 一開始會先把目前的 view 抓出來，判斷他是不是被初始化過
    * 如果有被初始化過，代表著之前就被使用過了，就可以把這個實體化過的 view 傳回去給 listview 了
    * 接著如果是 null，則透過 inflate 載入 layout 並進行初始化
  * <pre>
        @Override
        public View getView(int position, View convertView, ViewGroup parent) {
                View view = convertView;
                if(null == view){
                     // inflate ...
                } else{
                     // return this view
                }
                return view;
        }
   </pre>

[LayoutInflater]
* Inflater 用於動態載入 xml layout
  * findViewById() 用於載入特定 ID 的 widget or view
* Inflater.inflate() 在 framework 的實作 function signature
* <pre>
    public View inflate(XmlPullParser parser, ViewGroup root, boolean attachToRoot) { ... }
  </pre>
  * 若 root 是 null，則 attachToRoot 為 don't care
  * 若 root 非 null，attachToRoot 是 true，則載入的 layout 依附在 root
  * <pre>
        if (root != null && attachToRoot) {  
           root.addView(temp, params);  
        }
    </pre>
  * 若 root 非 null，attachToRoot 是 false，則載入的 layout 不依附 root，進行 re-layout
  * <pre>
        View temp = createViewFromTag(name, attrs);
        params = root.generateLayoutParams(attrs);  
        if (!attachToRoot) {  
            temp.setLayoutParams(params);  
        } 
    </pre>
  * Example:
  * <pre>
        LayoutInflater myInflater = LayoutInflater.from(getContext());
        View customView = myInflater.inflate(R.layout.custom_row, parent, false);
    </pre>
      *  其中
      * <pre>
            LayoutInflater layoutInflater = LayoutInflater.from( getContext() ); 
        </pre> 等價於

      * <pre>
            LayoutInflater layoutInflater = (LayoutInflater) context.getSystemService(Context.LAYOUT_INFLATER_SERVICE);  
       </pre>