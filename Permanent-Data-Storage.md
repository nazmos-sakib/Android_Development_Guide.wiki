### Shared Preference
* General concept
```
    //init shared preference
    SharedPreferences sharedPreferences = getSharedPreferences(getApplicationContext().getPackageName(), Context.MODE_PRIVATE);

    //saving data
    sharedPreferences.edit().putString("key","value").apply();

    //getting shared preference data

    //String
    String str = sharedPreferences.getString("key", default value);

    //Set
    HashSet<String > set = (HashSet<String>) sharedPreferences.getStringSet("notes",null);


```
* Data that needs to _**Serialized**_

Saving _**ArrayList**_ is an example that needs to serialized to save in Shared Preferences

> * Create a java file name "ObjectSerializer".

> * Copy paste code from [Object-Serializer](https://github.com/nazmos-sakib/Android_Development_Guide/wiki/Object-Serializer)

> * Saving Data
```
ArrayList<String> friends = new ArrayList<>();
friends.add("A");
friends.add("B");
friends.add("C");

try{
    String str = ObjectSerializer.serialized(friends). // [Object-Serializer]

    sharedPreferences.edit().putString("key",str).apply();

}catch(){
}
```
> * Extracting Data
```
ArrayList<String> newFriends = new ArrayList<>();
try{
    newFriend = (ArrayList<String>) ObjectSerializer.deserialized(sharedPreferences.getString("key", ObjectSerializer.serialized(new ArrayList<String>()))). // default value will be empty string

}catch(){
}

```

***
