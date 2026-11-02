* create menu resource directory
* create menu resource xml file
* add item 
```
<item android:title="@string/tweet" android:id="@+id/tweet"/>
<item android:title="@string/log_out" android:id="@+id/logout"/>
```

* code 
```
public class Class name extends AppCompatActivity {


    @Override
    public boolean onCreateOptionsMenu(Menu menu) {
        getMenuInflater().inflate(R.menu.tweet_menu,menu);
        return super.onCreateOptionsMenu(menu);
        //return true;
    }

    //to identify which menu is selected
    @Override
    public boolean onOptionsItemSelected(@NonNull MenuItem item) {
        switch (item.getItemId()) {
            case R.id.menuItem1:

                break;
            case R.id.menuItem2:

                break;

            default:
                break;
        }
        return super.onOptionsItemSelected(item);
    }

}
```