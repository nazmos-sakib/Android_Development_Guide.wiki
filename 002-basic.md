* variable decliaration
> _`val`_ keyword, the value cannot be changed/reassigned.

>  variables in Kotlin do not need to be declared with a specified type (like "String" for text or "Int" for numbers,) _**`if`**_ the variable is assigned when declaring. 
```
var name = "John"      // String (text)
val birthyear = 1975   // Int (number)
```
> with data type
```
val myNum: Int = 5                // Int
val myDoubleNum: Double = 5.99    // Double
val myLetter: Char = 'D'          // Char
val myBoolean: Boolean = true     // Boolean
val myText: String = "Hello"      // String
```
> mutable variable
```
var btn_go: Button ?= null
var ev_name: EditText ?= null;
```

* String Templates/Interpolation
```
var firstName = "John"
var lastName = "Doe"
println("My name is $firstName $lastName")
```

* If..Else Expressions
```
val time = 20
val greeting = if (time < 18) {
  "Good day."
} else {
  "Good evening."
}
println(greeting)
```
> When using `if` as an expression, you must also include `else` (required).
ommit the curly braces {} when `if` has only one statement:

* When 
Instead of writing many if..else expressions, you can use the when expression, which is much easier to read.
```
val day = 4

val result = when (day) {
  1 -> "Monday"
  2 -> "Tuesday"
  3 -> "Wednesday"
  4 -> "Thursday"
  else -> "Invalid day."
}
println(result)

// Outputs "Thursday" (day 4)
```

###  Arrays
* Array declaration and access the element 
```
val cars = arrayOf("Volvo", "BMW", "Ford", "Mazda")
cars[0] = "Opel"
println(cars.size)
```
* Check _if_ an Element Exists
```
if ("Volvo" in cars) {
  println("It exists!")
} else {
  println("It does not exist.")
}
```
* Loop
```
for (x in cars) {
  println(x)
}
```

### listOf()
> while value inside of array can be change(a[0]=2), in list it is not possible to change.
```
val list = listof(1,2,3)
list[0] = 6 **//error**
//in function
fun aFunction(list:List<Int>){}
```
* mutable list
> with mutable list it is possible to change the value after assign.\n
> it is also possible to `_add_` new value
```
val list = mutableListOf(1,2,3)
list[0] = 7
list.add(10)
list.remove(3)
list.removeAt(0) //remove value at position 0
```
* best practice
```
val list = mutableListOf<Int>()
for(i in 1..10){
  val x = readLine()?.toInt()
  if(x!=null){
  list.add(x)}
}
```

### Ranges
> With the [`for` loop](https://www.w3schools.com/KOTLIN/kotlin_for_loop.php), you can also create ranges of values with "..":
```
for (chars in 'a'..'x') {
  println(chars)
}
for (nums in 5..15) {
  println(nums)
}
```
* _**`until`**_ keyword
> insted of .. until can be used
```
for (i in 0 until list.size-1){}
```

### Function
> A function with two _Int_ parameter, and _Int_ _**return**_ type:
```
fun myFunction(x: Int, y: Int): Int {
  return (x + y)
}
```
* Shorter Syntax
`fun myFunction(x: Int, y: Int) = x + y`

* vararg
```
fun aFunction(vararg number: Int): Int{
   return num[0]
}
fun main(){
  val max = aFunction(listOf(1,2,3,4))
}
```
* function `Default` parameter value
```
fun aFun(s1: String, s2:String="Default value"){}
aFun(s2="new value",s1="first parameter in second place")
```

### EXTENSION FUNCTIONS
> adding extra function to the build in data type.

```
fun main(){
   val in:Int = 10
   in.isOdd()
}

fun isOdd():Boolean{return this%2!=0}

```
> isOdd() is not a built in function for `Int` data type. it does not need a parameter. `this` keyword is used to access the number

# OOP
* Create a Class
```
class Car(var brand: String, var model: String, var year: Int) {
  // Class function
  fun drive() {
    println("Wrooom!")
  }
}
```
* Create an Object
```
val c1 = Car("Ford", "Mustang", 1969)
  
// Call the function
c1.drive()
// Access the properties and add some values to it
c1.brand = "Ford"
println(c1.brand)   // Outputs Ford
```

### Inheritance
> `open` keyword is important for declaring that this class will be inherited
```
open class MyParentClass(
  val c:Int
){}


class MyChildClass(
  val a:Double
  val b:String
): MyParentClass( val c: Int) {
private val pi = 3.1416
  init{
  //any thing that is here will be executed after constructor
}

  fun myFunction() {
    println(c) // x is now inherited from the superclass
  }
}
```

### ABSTRACT CLASSES
> it is not possible to make a instance of a abstract class
* abstract class
```
abstract class AbsClass(
  val name:String
){
  init{}
  abstract fun aDemoFun():Int
  private fun aPrivateFunction():String{
  //some calculation
  return name
}
}
```
* inheritance class
```
class ChildClass():AbsClass("the name is john chena"){

@override
fun aDemoFun():Int{
return 3
}

}
```
## overloading 
### constructor overloading
* 
```
class ChildClass {
    constructor()
    constructor(a:Int,b:Int):this()
    constructor(a:Double,b:Double):this()
    init {

    }
}
```
```
class ChildClass(
    val a: String,
    val b:String
) {
    constructor():this("","")
    constructor(a:Int,b:Int):this(a.toString(),b.toString())
    constructor(a:Double,b:Double):this()
    init {

    }
}
```

## Objects
* usage `object` keyword
> does not needed to instantiate
```
object NewObject {
    val a:Boolean = true
}

NewObject.a //work like a static variable of a class.
```

## COMPANION OBJECTS
* in `OBJECT` class all variable and function are similar to static. but in `Companion object` some part can be like static/singleton
```
class MyClass(){
companion object{
        fun asd():MyClass{return MyClass()}
    }
}
val myClass = MyClass.asd()
```

# [singleton](https://www.baeldung.com/kotlin/singleton-classes)
```
class Singleton private constructor() {
    companion object {

        @Volatile
        private var instance: Singleton? = null

        fun getInstance() =
            instance ?: synchronized(this) {
                instance ?: Singleton().also { instance = it }
            }
    }

    fun doSomething() = "Doing something"
}


val instance = Singleton.getInstance()
```

## ANONYMOUS CLASSES
* as `abstract` class can not be instantiate, `anonymous` class is a way to use abstract class with out instantiate in a object
* abstract class
```
abstract class AbstractClass {
    constructor()
    abstract fun aFunction():Int
}
```
* anonymous class
```
fun main() {
        val abs = object : AbstractClass(){
            init {
                println("a anonymous class")
            }
            override fun aFunction(): Int {
                return 1
            } 
            fun aNewFun(){//it is possible to have new function that is not defined in the abstract class
             }

        }

    }
```


# EXCEPTIONS
```
        val x = try {
                    readln()?.toInt()
                } catch (e: Exception){
                    0
                } 
                finally {
                    //
                }
```

# LAMBDA
* passing function as a parameter
```
var list = (1 until 20).toList()
list = list.filter { it%2==0 }.sortedBy { it }  //lambda function
println(list)
```
* custom filter example
```
fun List<Int>.customFilter(customFunction:(Int)->(Boolean)):List<Int>{
        val cList = mutableListOf<Int>()
        for (i in this){
            if(customFunction(i)){
                cList.add(i)
            }
        }
        return cList
    }

list = list.customFilter { it>10 }
```

# GENERICS

