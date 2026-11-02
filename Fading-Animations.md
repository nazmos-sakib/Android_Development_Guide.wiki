### Idea 1:  changing alpha value of a view element
```
  ImageView imgView = findViewByID(R.id.imgView);
  imgView.animate().alpha(0).setDuration(2000);
  ```

### Idea 2:  Translation, scaling or rotation 
```
  imgView.animate().translatetionYBy(1000).setDuration(2000);
  ```


### Idea 3:  set a view out of viewfinder and make it appear in the sceen
```
  imageView.setX(-1000)  //out of the viewfinder
  imgView.animate().translatetionXBy(1000).rotation(3600).setDuration(2000);
  ```