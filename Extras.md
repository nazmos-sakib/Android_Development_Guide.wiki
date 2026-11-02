# [Adaptive Icons](https://developer.android.com/develop/ui/views/launch/icon_design_adaptive)

api 26 or higher



# Fonts - Downloadable and XML
### [Downloadable](https://developer.android.com/develop/ui/views/text-and-emoji/downloadable-fonts)
### [as XML](https://developer.android.com/develop/ui/views/text-and-emoji/fonts-in-xml)
ownload regular/italic/bold font and make a font family.
create a font resource directory. past the .ttf font files in the directory. then create a font-family
in family one can chose different front when the text style is either bolt/italic/regular
```
<?xml version="1.0" encoding="utf-8"?>
<font-family xmlns:android="http://schemas.android.com/apk/res/android">
    <font
        android:fontStyle="normal"
        android:fontWeight="400"
        android:font="@font/lobster_regular" />
    <font
        android:fontStyle="italic"
        android:fontWeight="400"
        android:font="@font/lobster_italic" />
</font-family>
```

# [Picture in Picture](https://developer.android.com/develop/ui/views/picture-in-picture)
> api 26
> _**manifest**_ by setting `android:supportsPictureInPicture="true"`
```
<activity android:name="VideoActivity"
    android:resizeableActivity="true"
    android:supportsPictureInPicture="true"
    android:configChanges=
        "screenSize|smallestScreenSize|screenLayout|orientation"
    ...
```
> on PIP button call _`enterPictureInPictureMode();`_. this will trigar PIP mode.
> to farther make it user friendly and show less information

```
@Override
    public void onPictureInPictureModeChanged(boolean isInPictureInPictureMode) {
        super.onPictureInPictureModeChanged(isInPictureInPictureMode);

        if (isInPictureInPictureMode){
            //going into PIP
            //hide views that you dont want to show
            binding.btnPip.setVisibility(View.GONE);
            Objects.requireNonNull(getSupportActionBar()).hide();
            binding.textView.setText("$30BTC");
        } //going out of PIP
          view.setVisibility(View.VISIBLE)
          Objects.requireNonNull(getSupportActionBar()).show();
    }
``` 

