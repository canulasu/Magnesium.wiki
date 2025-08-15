## Keywords

Magnesium code is not all about functions. Many operations and functions require keyword based operations, especially those involving memory, variables, and blocks of code (while loops, if statements, functions, etc)

### var

This is one of the keywords used to declare variables in Magnesium. Any variables declared using this keyword will be local and relative to their own [block]() of code. The usage is very simple. In a new command, weather its separated by newline or by a semicolon character, start with the var keyword. Then comes the name of the variable. Please note that variables are case-sensitive and characters such as spaces, semicolons, or newlines can not be used in variables. Then follows and equals sign and the contents of the variable. Below are some examples to help you understand.

```
var x = 16
var y = "Hello, World!"
var z = $x + $x
var b = math.pi() // only works if the os module is imported
```

### global

This keyword is the exact same as the var keyword but used to declare variables at a global scale. Variables declared using global will be included in if statements, functions, and other isolated blocks of code. This makes it helpful in projects with a lot of conditional logic or functions.

#### if

This keyword is used for declaring if statements. It is also an isolated [block]() and can only access its local and relative global scopes (modules, variables). Think of if statements as automatic functions that only execute if their condition is true. This keyword is used as the example given below.

```
if condition {
    code
}
```

Conditions are not wrapped in parenthesis or grouping symbols as in other languages such as C and C++. An examples usecase is given below.

```
var x = 5

if $x > 1 {
    println("$x is larger than 1!")
}
```

This is true because x is equal to 5 and 5 is larger than 1. This means that this will go ahead and execute the code within the if statement.

#### function

Functions are also [blocks]() in the Magnesium Language. They are declared using the function command in a very simple form as specified below.

```
function name() {
    code
}
```

Functions are case sensitive objects which are used to group and reuse code in a fast and efficient way. This is also the case in almost all known programming languages. Please note that function names are case sensitive and cause errors if cited or called incorrectly.

Below is an example of a simple function that prints the string ```"Hello, World!"```.

```
function helloWorld() {
    println("Hello, World!")
}
```

#### call
The call keyword is used to call functions. Calling a function is basically reusing and executing the code stored in the function and its contents. You can call a function by writing call and following with the name of the function. Please use case sensitive names as incorrect capitalization will lead to errors.

Below is an example of a Magnesium snippet declaring and calling a function which prints the string ```"Hello, World!"```.

```
function helloWorld() {
    println("Hello, World!")
}

call helloWorld()
```

You can also avoid the parenthesis and directly write the function name if there are no arguments like this:

```
call helloWorld
```

### exit
This keyword can be used to exit the Magnesium program on demand without raising any errors.

### while
While is used to declare while loops. While loops are functions which automatically execute until their condition is false. While loops can be declared like so:

```
while condition {
    code
}
```

Below is a real world example which iterates until x is equal 5

```
global x = 5

while $x > 4 {
    println($x)
}
```

This will continue infinitely since the variable x is never being modified.

### include

The include keyword is a keyword used to import external scripts or built in modules into the main Magnesium script. A module is basically a file of code copied into the main file. This helps organize different functions into different files and still being able to use them in the main script.

You may use the include keyword followed by the desired file or module name. (Please do not include file extensions (.mg, .magnesium) in module names. So mylibrary.mg would become mylibrary)

```
include os // built in module
```

This copies the entire contents of the built in os module into the main script that you want to run.
