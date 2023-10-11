### Simple Audio Demo
**Step 1:** create _**raw**_ directory in _**res**_

**XML**

for audio there is no xml view. The idea is, clicking any view run some code to play audio

**JAVA**
```
.
.
MediaPlayer player = MediaPlayer.create(this, R.raw.name);
AudioManager audioManager = (AudioManager)getSystemService(AUDIO_SERVICE);

.
.
play.setOnClickListener(View->{
  player.start();
});
.
.
pause.setOnClickListener(View->{
   if(check if audio is playing){  
     player.start();
   }

});
.
.
.
```


***
### Audio volume Seeking
**XML**
* add a _**seekBar**_ view in xml layout

**JAVA**
```
.
.
SeekBar volume = findViewById(R.id.seekBar);
volume.setMax(audioManager.getStreamMaxVolume(AudioManager.STREAM_MUSIC));  //set seekBar max range
volume.setProgress(audioManager.getStreamVolume(AudioManager.STREAM_MUSIC)); //set seekBar to current position

volume.setOnSeekBarChangeListener(new SeekBar.OnSeekBarChangeListener(){
@override
public void onProgressChange(Seekbar seekBar, int i, boolean b){
  audioManager.setStreamVolume(AudioManager.STREAM_MUSIC,i.0)
}

@override
public void onStartTrakingTouch(Seekbar seekBar){

}

@override
public void onStopTrackingTouch(Seekbar seekBar){

}
});
```

***
### Scrubing (Seeking forward and backward)
**XML**
* add a _**seekBar**_ view in xml layout

**JAVA**
```
.
.
SeekBar scrub = findViewById(R.id.seekBar);
scrub.setMax(player.getDuration());  //set duration as seekBar max range


scrub.setOnSeekBarChangeListener(new SeekBar.OnSeekBarChangeListener(){
@override
public void onProgressChange(Seekbar seekBar, int i, boolean b){
  player.seekTo(i);
}

@override
public void onStartTrakingTouch(Seekbar seekBar){
   player.pause();
}

@override
public void onStopTrackingTouch(Seekbar seekBar){
  player.start();
}
});

new Timer().scheduleAtFixRate(new TimerTask(){
@overrride
public void run(){
  scrub.setProgress(player.getCurrentPosition()); //set seekBar to current audio played position
}, 0, 300}) //no delay and run in every 300 milisecond
```
