
# Import library 
<details>
  <summary>Click to expand/collapse</summary>
  
  <!-- Content goes here -->

```
package com.example.compass;

import androidx.annotation.NonNull;
import androidx.appcompat.app.AppCompatActivity;
import androidx.core.app.ActivityCompat;
import androidx.core.content.ContextCompat;

import android.Manifest;
import android.app.AlertDialog;
import android.content.DialogInterface;
import android.content.Intent;
import android.content.pm.PackageManager;
import android.net.Uri;
import android.os.Bundle;
import android.provider.Settings;
import android.view.View;
import android.widget.Button;
import android.widget.ExpandableListAdapter;
import android.widget.TextView;
```
  
</details>

# Main code
```
public class RuntimeAskPermission extends AppCompatActivity {

    private static final int REQUEST_LOCATION_CODE = 1234;
    .
    .
    .

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        .
        .
        .

        //Check if location permission is granted or not
        if (ContextCompat.checkSelfPermission(this, Manifest.permission.ACCESS_FINE_LOCATION)== PackageManager.PERMISSION_GRANTED){
            //if granted
            textView.setText("Permission granted");
        } else { //if not granted
            textView.setText("Permission not granted");
        }

        ask_permission.setOnClickListener(this::askForPermission);
        .
        .
        .

    }

    public void askForPermission(View view) {
        if (ContextCompat.checkSelfPermission(RuntimeAskPermissionTuto.this, Manifest.permission.ACCESS_FINE_LOCATION)!= PackageManager.PERMISSION_GRANTED){
            //ask permission again
            if (ActivityCompat.shouldShowRequestPermissionRationale(RuntimeAskPermissionTuto.this,Manifest.permission.ACCESS_FINE_LOCATION)){
                new AlertDialog.Builder(RuntimeAskPermissionTuto.this)
                        .setMessage("We need permission for fine location")
                        .setCancelable(false)
                        .setPositiveButton("ok", new DialogInterface.OnClickListener() {
                            @Override
                            public void onClick(DialogInterface dialogInterface, int i) {
                                ActivityCompat.requestPermissions(
                                      RuntimeAskPermission.this, 
                                      new String[] {Manifest.permission.ACCESS_FINE_LOCATION},REQUEST_LOCATION_CODE
                                ); //function call
                            }
                        })
                        .show();
            } else { //first time ask for permission
                ActivityCompat.requestPermissions(this, new String[] {Manifest.permission.ACCESS_FINE_LOCATION},REQUEST_LOCATION_CODE);
            }
        } else {
            // permission is granted
            // TODO
            textView.setText("Permission granted");
        }
    }

    @Override
    public void onRequestPermissionsResult(int requestCode, @NonNull String[] permissions, @NonNull int[] grantResults) {
        super.onRequestPermissionsResult(requestCode, permissions, grantResults);
        if (requestCode == REQUEST_LOCATION_CODE){
            if (grantResults.length>0 && grantResults[0] == PackageManager.PERMISSION_GRANTED){
                //permission granted
                //TODO
                textView.setText("Permission granted");
            } else {    //permission not granted
                if (!ActivityCompat.shouldShowRequestPermissionRationale(RuntimeAskPermission.this,Manifest.permission.ACCESS_FINE_LOCATION)){
                    //permanently denied permission
                    new AlertDialog.Builder(RuntimeAskPermission.this)
                            .setMessage("You have permanently denied this permission, go to settings to enable this permission")
                            .setCancelable(false)
                            .setPositiveButton("Go to settings", new DialogInterface.OnClickListener() {
                                @Override
                                public void onClick(DialogInterface dialogInterface, int i) {
                                  //if this time user chose to give permission then redirect to device settings
                                    gotoApplicationSettings();
                                }
                            })
                            .setNegativeButton("Cancel",null)
                            .setCancelable(false)
                            .show();
                } else {
                    // not granted, handle error
                    textView.setText("Permission not granted");
                }

            }

        }

    }

    private void gotoApplicationSettings(){
        Intent intent = new Intent();
        intent.setAction(Settings.ACTION_APPLICATION_DETAILS_SETTINGS);
        Uri uri = Uri.fromParts("package", this.getPackageName(), null);
        intent.setData(uri);
        startActivity(intent);
    }
}
```