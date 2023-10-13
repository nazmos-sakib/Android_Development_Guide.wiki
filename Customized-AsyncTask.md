### Example 1
* _**Calling AsyncTask**_

```
            new CustomAsyncTask(
                    param,
                    callBackParam->{
                        System.out.println(src);
                        //playPronunciation(src.toString());

                        callback.onCallback(callBackParam);

                    }).execute();
```

* _**Impementation (Extended AsyncTask)**_

```
//1. Params, the type of the parameters sent to the task upon execution.
//2. Progress, the type of the progress units return during the background computation.
//3. Result, the type of the result of the background computation return.

public class CustomAsyncTask extends AsyncTask<Void, Void, String> { //<Params,Progress,Result>
    private static final String TAG = "NetworkTask";
    
    private String param;
    Callback callback;
    String callBackParam;

    public CustomAsyncTask(String arg1,Callback callback) {
        param = arg1;
        this.callback = callback;
    }

    @Override
    protected String doInBackground(Void... voids) {
        try  {
            //
            callback.onCallback(callBackParam);

        } catch (Exception e) {
            Log.d(TAG, "doInBackground: "+word);
            
            callback.onCallback(null);
        }
        return null;
    }

    @Override
    protected void onPostExecute(String result) {
        super.onPostExecute(result);
        if (result != null) {
            // Update your UI with the parsed HTML content here
            System.out.println("onPostExecution");
            //callback.onCallback(callbackParam);
        } else {
            // Handle errors here
        }
    }

    private void someFunc throws IOException {
        
    }
}
```
### Example 2
* get something in return from doInBackground()


```
public class CustomAsyncTask extends AsyncTask<String, Void, String> {
.
.
    protected String doInBackground(String... strings) {
    .
    .
     return string[0]
    }

}
```
```
String result = new CustomAsyncTask().execute("arg1","arg2").get();
```
