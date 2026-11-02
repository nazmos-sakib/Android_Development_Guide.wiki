# LocationManager

* by `android.location.LocationManager;`
* it need a _LocationListener_


```
public class ClassName implements LocationListener {
   //variable
    private LocationManager locationManager;

    // this function must be call before asking for location
    public void aFunction(){
        locationManager = (LocationManager) this.getSystemService(Context.LOCATION_SERVICE);
        //check permission
        if (ContextCompat.checkSelfPermission(this, Manifest.permission.ACCESS_FINE_LOCATION) != PackageManager.PERMISSION_GRANTED) {
            //permission not found
            /ask for permission
            ActivityCompat.requestPermissions(this, new String[]{Manifest.permission.ACCESS_FINE_LOCATION,Manifest.permission.ACCESS_COARSE_LOCATION}, 1);
        } else {
            //previously permission granted
            Location lastKnownLocation = getLocation();
            if (lastKnownLocation != null){
                doSomething(lastKnownLocation);
            }
        }
    }


    public void doSomething(@NonNull Location location) {
        .
        .
    }


    //when user grant location permission this function is called
    @Override
    public void onRequestPermissionsResult(int requestCode, @NonNull String[] permissions, @NonNull int[] grantResults) {
        super.onRequestPermissionsResult(requestCode, permissions, grantResults);

        if (requestCode == 1) {
            if (grantResults.length > 0 && grantResults[0] == PackageManager.PERMISSION_GRANTED) {
                Location lastKnownLocation = getLocation();
                if (lastKnownLocation != null){
                    doSomething(lastKnownLocation);
                }
            }
        }
    }

    //interface LocationListener
    @Override
    public void onLocationChanged(@NonNull Location location) {
        doSomething(location);
    }

    private Location getLocation(){
        if (ContextCompat.checkSelfPermission(this, Manifest.permission.ACCESS_FINE_LOCATION) == PackageManager.PERMISSION_GRANTED) {
            locationManager.requestLocationUpdates(LocationManager.GPS_PROVIDER, 0, 0, this); //__this__ refers to LocationListener
            Location lastKnownLocation = locationManager.getLastKnownLocation(LocationManager.GPS_PROVIDER);
            if (lastKnownLocation!=null){
                return lastKnownLocation;
            } else {
               //change of network provider
                lastKnownLocation = locationManager.getLastKnownLocation(LocationManager.NETWORK_PROVIDER);
                if (lastKnownLocation!=null){
                     return lastKnownLocation;
                }
            }
        }
        return null;
    }

```
***
