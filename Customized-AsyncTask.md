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

# Thread

***
* Customized thread object
```
public class PrimeFinderThread extends Thread{
    List<Integer> primes;
    int lower;
    int range;

    public PrimeFinderThread(int lower, int range) {
        this.primes = new ArrayList<>();
        this.lower = lower;
        this.range = range;
    }

    public List<Integer> getPrimes() {
        return primes;
    }

    public void run(){
        primes = Primes.findPrimes(this.lower,this.range);
    }
}
```

1. create some object of the PrimeFinderThread
2. start the Thread
3. wait until all thread are finished
4. collect data from each thread

```
    public static void main(String[] args) {
           
            int numberOfThread = 4;
            //array of thread
            PrimeFinderThread[] threads = new PrimeFinderThread[numberOfThread];
            
            threads[i] = new PrimeFinderThread(lower+i*threadRange,threadRange);
            //calculating execution time 
            long start = System.currentTimeMillis();
            for (int i = 0;i<numberOfThread;i++){
                threads[i].start();
            }
            //join function waits to finish theread execution. then marge with main thread
            for (int i = 0;i<numberOfThread;i++){
                try {
                    threads[i].join();
                } catch (InterruptedException e) {
                    e.printStackTrace();
                }
            }
            //after execution finish collect result.
            int sum = 0;
            for (int i = 0;i<numberOfThread;i++){
                sum+= threads[i].getPrimes().size();
            }
            long end = System.currentTimeMillis();
            //execution time calcutaion
            System.out.println("Time needed with threads "+ ((end - start)) + " msec");
            System.out.println(result);
    }
``` 