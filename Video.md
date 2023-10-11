**Step 1**: create _**raw**_ directory in _**res**_

XML
```
<VideoView> 

</VideoView>
```
Java
```
onCreate(){
.
.

VideoView video = findViewById(R.id.videoView);
videoView.setVideoPath("android.resource://"+getPackageName()+"/"+R.raw.name);
MediaController controller = new MediaController(this);
controller.setAnchorView(video);
video.setMediaController(controller);
video.start();
.
.
.
}
```