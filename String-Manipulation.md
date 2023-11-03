* Split
```
String[] splitString = myString.split("x");
sout(Arrays.toString(splitString));
```

***

* startsWith
```
String splitString = str.startsWith(needle, index);
```

***
* SubString

`str.substring(startIndex,endIndex)`

***
* Regx
```
Pattern p = Pattern.compile("regx");
Matcher m = p.matcher(str)
while(m.find()){
 sout(m.group(1))
}
```
* usefull Regx

```
str = "Mississippi;
regx = "Mi(.*?pi)"  //extract anything in between Mi&pi 
```