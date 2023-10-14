```
String jsonStr = "JSON string";
try{
   JSONObject jsonObj = new JSONObject(jsonStr);
   String weatherInfo = jsonObj.getString("weather");
   JSONArray arr = new JSONArray(weatherInfo);
   
   for(i=0;i<arr.length();i++){
      JSONObject jsonPart = arr.getJSONObject(i);
      sout(jsonPart.getString("key"));
   }
   
} catch(){}
```