### **Handler**
* Do Something After a certain time.
```
    //after 800ms
    new Handler().postDelayed(new Runnable() {
      @Override
      public void run() {
      // do stuff
      
     }
   }, 800);
```

***
### Runnable

```
Runnable run = new Runable(){
@override
public void run(){
}
}
```

***

###  ScheduledExecutorService

>*  schedule() // run something after a preriod of time
>*  scheduleAtFixedRate() // run something repeatedly at a certain time interval

```
        ScheduledExecutorService executor = Executors.newScheduledThreadPool(5);

        executor.schedule(() -> {
            System.out.println("Task is running after 5 seconds.");
        }, 5, TimeUnit.SECONDS);

        executor.scheduleAtFixedRate(() -> {
            System.out.println("Task is running repeatedly every 2 seconds.");
        }, 0, 2, TimeUnit.SECONDS);

        executor.shutdown(); // to close an execution

```

***
### Timer
* Implement with Runnable and Handler

Execute something in every second
```
Handler handler = new Handler()
Runnable run = new Runable(){
 @override
 public void run(){
  Log.i("run: ","a second passed by");
  handler.postDelayed(this,1000)
 }
}
handler.post(run);
```

* CountDownTimer

for 10s and iterate execution in every second 
```
new CountDownTimer(10000, 1000){ //10s, 1s
 public void onTick(long millisesondsUntillDone){
  //code
  Log.i("onTick",millisecondsUntillDone)
 }
 public void onFinish(){
  Log.i("onFinish","count down finish")
 }
}.start();
```

* scheduleAtFixRate
```
new Timer().scheduleAtFixedRate(new TimerTask(){
@overrride
public void run(){
  Log.i("scheduleAtFixRate","task is running")
}, 0, 300}) //no delay and run in every 300 milisecond
```
find a solution to stop Timer execution // call .shutdown() to stop execution