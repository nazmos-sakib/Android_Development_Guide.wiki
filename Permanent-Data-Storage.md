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
### SQLite Database

```
.
.
try{
	//initiate databse
	SQLiteDatabase myDatabase = this.openOrCreateDatabase("User",MODE_PRIVATE,null);
	
	//create table
	myDatabase.execSQL("CREATE TABLE IF NOT EXISTS users (name VARCHAR, age INT(3), id INTEGER PRIMARY KEY)");
	
	//insert
	myDatabase.execSQL("INSERT INTO users(name,age) VALUES('Nick',28)");
	.
	.
	//view
	Cursor c = myDatabase.rawQuery("SELECT * FROM users Where age > 18",null);
        //Cursor c = myDatabase.rawQuery("SELECT * FROM users Where name = "nick" AND age > 18",null);
        //Cursor c = myDatabase.rawQuery("SELECT * FROM users Where name = "nick" LIKE '%a%' LIMIT 1",null);
	int idIndex = c.getColumnIndex("id");
	int nameIndex = c.getColumnIndex("name");
	int ageIndex = c.getColumnIndex("age");
	c.moveToFirst();
	while(c!=null){
		log('name',c.getString(nameIndex));
		log('age',c.getInt(ageIndex));
		c.moveToNext();
	}
	.
	.
	//delete
	myDatabase.execSQL("DELETE FROM users WHERE id = 4");
} catch(){}
```