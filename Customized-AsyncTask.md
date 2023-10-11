* _**calling AsyncTask**_

```
            new CustomAsyncTask(
                    param,
                    callBackParam->{
                        System.out.println(src);
                        //playPronunciation(src.toString());

                        callback.onCallback(callBackParam);

                    }).execute();
```

* _**Extended AsyncTask**_

```
public class CustomAsyncTask extends AsyncTask<Void, Void, String> {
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