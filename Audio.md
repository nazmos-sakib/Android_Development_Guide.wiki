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

### SoundPool

```
.
.
.
//play sound-------------------------------
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.LOLLIPOP ){
            AudioAttributes audioAttributes = new AudioAttributes.Builder()
                    .setUsage(AudioAttributes.USAGE_ASSISTANCE_SONIFICATION )
                    .setContentType(AudioAttributes.CONTENT_TYPE_SONIFICATION)
                    .build();
            soundPool = new  SoundPool.Builder()
                    .setMaxStreams(6)
                    .setAudioAttributes(audioAttributes)
                    .build();
        } else {
            soundPool = new SoundPool(6, AudioManager.STREAM_MUSIC,0);  //stream_music means if headPhone is connected play in headPhone
        }

        sound1 = soundPool.load(this, R.raw.water_pouring_a,1);
        soundPool.play( 
                sound1, 1, 1, 0, 0, 1); 
            soundPool.autoPause(); 
.
.
.

```

***

### MediaPlayer - Play sound From online URL

```
        MediaPlayer mediaPlayer = new MediaPlayer();
        mediaPlayer.setAudioStreamType(AudioManager.STREAM_MUSIC);

        try {
            mediaPlayer.setDataSource(src);
            // below line is use to prepare
            // and start our media player.
            mediaPlayer.prepare();
            mediaPlayer.start();
       } catch (IOException e) {
            e.printStackTrace();
       }
    
```

***
### MediaPlayer - Play sound From ByteArray
```
byte[] mp3SoundByteArray = .......;
MediaPlayer mediaPlayer = new MediaPlayer();

        try {
            // create temp file that will hold byte array
            File tempMp3 = File.createTempFile("word", "mp3", context.getCacheDir());
            tempMp3.deleteOnExit();
            FileOutputStream fos = new FileOutputStream(tempMp3);
            fos.write(mp3SoundByteArray);
            fos.close();

            // resetting mediaplayer instance to evade problems
            mediaPlayer.reset();

            FileInputStream fis = new FileInputStream(tempMp3);
            //ByteArrayMediaDataSource a = new ByteArrayMediaDataSource(mp3SoundByteArray);
            mediaPlayer.setDataSource(fis.getFD());

            mediaPlayer.prepare();
            mediaPlayer.start();
        } catch (IOException ex) {
            //String s = ex.toString();
            ex.printStackTrace();
        }

```
