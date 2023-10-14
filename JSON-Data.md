```
String jsonStr = "JSON string";
try{
   JSONObject jsonObj = new JSONObject(jsonStr);
   String weatherInfo = jsonObj.getString("weather");
   JSONArray arr = new JSONArray(weatherInfo);
   
   
   
} catch(){}
```