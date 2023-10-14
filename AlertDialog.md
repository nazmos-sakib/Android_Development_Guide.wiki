# General dialog box

``` 
                new AlertDialog.Builder(this)
                .setIcon(R.drawable....)
                .setMessage("You have permanently denied this permission, go to settings to enable this permission")
                .setCancelable(false)
                .setPositiveButton("Go to settings", new DialogInterface.OnClickListener() {
                    @Override
                    public void onClick(DialogInterface dialogInterface, int i) {
                        gotoApplicationSettings();
                    }
                })
                .setNegativeButton("Cancel",new DialogInterface.OnClickListener() {
                    @Override
                    public void onClick(DialogInterface dialogInterface, int i) {
                        dismiss();
                    }
                })
                .setCancelable(false)
                .show();
```

# Dialog Box With Custom layout

```
        AlertDialog locationDetailsDialog = new AlertDialog.Builder(activityContext)
                .setTitle("Details")
                .setMessage("you can clear the marker by clicking CLEAR button. " +
                        "If you want to add this location to the map click ADD button")
                .create();

        // Inflate the view containing the EditText and Button
        LayoutInflater inflater = LayoutInflater.from(activityContext);
        View view = inflater.inflate(R.layout.add_fragment_add_to_server_dialog, null);

        // Set the view to the AlertDialog
        locationDetailsDialog.setView(view);

        //chose image to upload text view.
        TextView uploadImg = view.findViewById(R.id.tv_upload_dialogbox);
        uploadImg.setOnClickListener(View->{

        });

        //
        Button btnSubmit = view.findViewById(R.id.btn_submit_dialogbox);
        btnSubmit.setOnClickListener(View->{
           
        });

        // upon clicking cancel button it will close this dialog box
        Button btnCancel = view.findViewById(R.id.btn_cancel_dialogbox);
        btnCancel.setOnClickListener(View->{
            locationDetailsDialog.cancel();
        });



        // Create and show the AlertDialog
        locationDetailsDialog.show();        
```