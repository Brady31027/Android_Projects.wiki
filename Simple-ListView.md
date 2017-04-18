[ Procedure ]
* Create a new ArrayAdapter and pass it the 3 things it needs:
  * A context (Your Activity inherits from Context)
  * A Layout (android.R.layout has some built in ones)
  * An array of strings (myStringArray is one )
* Connect the ListView to the Adapter by using the method setAdapter().
* Use setOnItemClickListener to set an event listener on the ListView for when someone clicks 