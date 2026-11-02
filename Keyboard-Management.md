* 
```
.
.
public class MainActivity implements View.OnClickListener, View.OnKeyListener{
	.
	. 
	@Override
	public boolean onKey(View view, int i, KeyEvent keyEvent){
		if (i==KeyEvent.KEYCODE_ENTER && keyEvent.getAction() == KeyEvent.ACTION_DOWN {
			//if enter key or down arrow key is presed then run code
			//do things here
			hideKeyboard();
		}

		return false;
	}
	. 
	. 
	@Override
	public void onClick(View view){
		if (view.getId()== R.id.viewId) {
			//
			hideKeyboard();
		}
	}
	.
	. 
	@Override
	protected void onCreate(){
		.
		EditTextView.setOnKeyListener(this);  //this triger onKey function
	}

	//implements the functionality of hiding keyboard upon clicking anywhere in the page
    private void hideKeyboard() {
        InputMethodManager inputMethodManager = (InputMethodManager) ctx.getSystemService(Activity.INPUT_METHOD_SERVICE);
        /*
        View currentFocus = getActivity().getCurrentFocus();
        if (currentFocus != null) {
            inputMethodManager.hideSoftInputFromWindow(currentFocus.getWindowToken(), 0);
        } 
        */
        
        inputMethodManager.hideSoftInputFromWindow(getActivity().getCurrentFocus().currentFocus.getWindowToken(), 0);
    }

}

```