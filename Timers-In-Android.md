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
new Timer().scheduleAtFixRate(new TimerTask(){
@overrride
public void run(){
  Log.i("scheduleAtFixRate","task is running")
}, 0, 300}) //no delay and run in every 300 milisecond
```
find a solution to stop Timer execution