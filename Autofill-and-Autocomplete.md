# AutoComplete

> find AutoCompleteTextView in pallete
```
<AutoCompleteTextView
        android:id="@+id/autoCompleteTextView"
        ... />
```

```
private static final String[] COUNTRIES = new String[] {
            "Belgium", "France", "Italy", "Germany", "Spain"
    };

protected void onCreate(Bundle icicle) {
         ....
         ArrayAdapter<String> adapter = new ArrayAdapter<String>(this,
                 android.R.layout.simple_dropdown_item_1line, COUNTRIES);
         
         bindings.AutoCompleteTextView.setAdapter(adapter);
bindings.AutoCompleteTextView.setThreshold(1); //show suggestion after how many character
     }
```

# [Autofill](https://developer.android.com/guide/topics/text/autofill-optimize#java)
>usually in edit text view.
so in any edit text add 
```
android:autofillHints="username"
```
```
EditText password = findViewById(R.id.password);
password.setAutofillHints(View.AUTOFILL_HINT_PASSWORD);
```
(https://developer.android.com/guide/topics/text/autofill-optimize#force)
```android:importantForAutofill="no"
```