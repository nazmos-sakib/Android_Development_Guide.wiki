## Step 1:  
-create "anim" dir in "res"  
-create "slide_in_bottom.xml" file
```
<?xml version="1.0" encoding="utf-8"?>
<set xmlns:android="http://schemas.android.com/apk/res/android">
    <translate
        android:duration="@android:integer/config_mediumAnimTime"
        android:fromYDelta="100%p"
        android:toYDelta="0"
        />
</set>
```
-create "slide_out_bottom.xml" file
```
<?xml version="1.0" encoding="utf-8"?>
<set xmlns:android="http://schemas.android.com/apk/res/android">

    <translate
        android:duration="@android:integer/config_mediumAnimTime"
        android:fromYDelta="0"
        android:toYDelta="100%p"
        />

</set>
```

## Step 2:
-add this in theme.xml"
```
<style name="DialogAnimation">
  <item name="android:windowEnterAnimation">@anim/slide_in_bottom</item>
  <item name="android:windowExitAnimation">@anim/slide_out_bottom</item>
</style>
```

## Step 3:
-create "bottom_sheet_layout.xml"
```
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:layout_margin="10dp"
    android:background="@drawable/bookmark_bottom_sheet_bg"
    android:orientation="vertical">

    <androidx.recyclerview.widget.RecyclerView
        android:id="@+id/recView_bookmarksFragment"
        android:layout_width="match_parent"
        android:layout_height="match_parent" />

    <ProgressBar
        android:id="@+id/progressBar_bookmarkFragment"
        style="?android:attr/progressBarStyle"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_gravity="center|center"/>
</LinearLayout>
```
## Step 4:

```
    public void showBookmarkBottomSheet() {

        final Dialog dialog = new Dialog();
        dialog.requestWindowFeature(Window.FEATURE_NO_TITLE);
        dialog.setContentView(R.layout.bookmark_bottom_sheet_layout);

        ProgressBar progressBar = dialog.findViewById(R.id.progressBar_bookmarkFragment);
        
        progressBar.setVisibility(View.INVISIBLE);

        dialog.show();
        dialog.getWindow().setLayout(ViewGroup.LayoutParams.MATCH_PARENT,ViewGroup.LayoutParams.WRAP_CONTENT);
        dialog.getWindow().setBackgroundDrawable(new ColorDrawable(Color.TRANSPARENT));
        dialog.getWindow().getAttributes().windowAnimations = R.style.DialogAnimation;
        dialog.getWindow().setGravity(Gravity.TOP);

    } 
```