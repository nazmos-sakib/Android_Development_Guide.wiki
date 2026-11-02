### ArrayListMultimap
* Add dependency
`
    implementation ("com.google.collections:google-collections:1.0-rc2")
`
* 
```
private Multimap<KeyClass, ModelCass> obj = ArrayListMultimap.create();
obj.put(key, modelObj);
Map.Entry<String,Wort> entry;
List<Map.Entry<String, Wort>> wordEntries = new ArrayList<>(
                    obj.entries());
obj.remove(entry.getKey(),entry.getValue());
```