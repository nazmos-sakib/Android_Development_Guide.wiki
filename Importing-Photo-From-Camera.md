* Manifest permission
```
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
    <uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
```

* New
```
public class MainActivity{
        .
	. 
	@Override
	protected void onCreate(){
		.
		.
	uploadImg.setOnClickListener(View->{
            //ChoseLocalImage();
            //mTakePhoto.launch("image/*");
            onActivityResultLauncher(view.findViewById(R.id.iv_locationPic_dialogbox));
        });

	}

	@Override
        public void onActivityResultLauncher(ImageView imageView) {
          chosenImageDialogBOx = imageView;
          mTakePhoto.launch("image/*");
        }
.
.
}
```

***
* Old

```
public class MainActivity implements View.OnClickListener, View.OnKeyListener{
	.
	.
	public void getPhoto(){
		Intent intent  = new Intent(Intent.ACTION_PICK, MediaStore.Image.Media.EXTERNAL_CONTENT_URI);
		startActivityForResult(intent,1);
	}

	@Override
	public void onRequestPermissionResult(int requestCode, @NonNull String[] permossions,  @NonNull int[]){
		super.onRequestPermissionResult(requestCode, permossions,);
		if (requestCode == 1) {
			if (grantRequests.length>0 && grantResult[0] == PackageManager.PERMISSION_GRANTED) {
				getPhoto();
			}
		}

	}
	. 
	@Override
	protected void onCreate(){
		if (checkSelfPermision(Manifest.permossion.RED_EXTERNAL_STORAGE) != PackageManager.PERMISSION_GRANTED) {
			//doesnot have permission
			//ask for permnision
			requestPermisions(new String[]{Manifest.permossion.RED_EXTERNAL_STORAGE},1);
		} else{
			//have permision
			getPhoto();
		}

	}

	@Override
	protected void onActivityResult(int requestCode, int resultCode, Intent data){
		super.onActivityResult(requestCode,resultCode,data);
		Uri selectedImage = data.getData();
		if (requestCode == 1 && resultCode == RESULT_OK && data != null) {
			try{
				Bitmap bitmap = MediaStore.Images.Media.getBitmap(this,getContentResolver(),selectedImage);
				ImageView imgView = findViewById(R.id...);
				imgView.setBitmap(bitmap);
			} catch (){}
		}
	}

}
```