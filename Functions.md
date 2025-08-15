## Built in commands

The Magnesium language has a variety of built in commands to be used easily for full featured development. These functions are meant to make scripting and fast prototyping easier for the developer. Please note that commands are case sensitive and may lead to errors if capitalized incorrectly.

### println()

This command is the standard for printing text to the console output. It will print the arguments passed into the console along with a newline character. It accepts 1 argument which can be integers, floats, or strings (in plain or variable form). Note that this function supports addition if integer variables directly within the command.

Example with plain string:

```
println("Hello, World")
```

Example with integer variables:

```
var x = 6
var y = 10
println($x + $y)
```

### print()

This command is the exact same as the println command execpt that it does not print a newline character along with the parameters. This is the equivalent of printf() in C or print(string, end="")

```
print("Hello, World")
```

Example with integer variables:

```
var x = 6
var y = 10
print($x + $y)
```

### exec()

The exec() command is used for dynamically executing strings of Magnesium code. This is similar to the Pythonic counterpart or eval() or exec() functions in other languages. To use the function, just pass any string of code or variable shortcut (takes only one argument) as the argument and the code will be dynamically interpreted at runtime by the Magnesium interpreter. Please note that variables and functions are seperate from teh main file and run in their own isolated compartment similar to functions.

Please note that this command is one of the more resource heavy commands as it calls the entire Magnesium interpreter and parser every time it is called.

Example usage:

```
exec("println("Hello, World!")")
```

Or perhaps a more satirical example:

```
exec(exec(exec(exec(exec(println("Hello, World!"))))))
```

### exit()
This command can be used to exit the Magnesium program on demand without raising any errors.

### prompt()

This command is used to get text input from the user. This is the equivalent of the input() function in Python. It can be used within a local or global variable declaration but can also be used as a standalone command from the script or REPL environment.

Example usage in the REPL environment:

```
>>> var x = prompt("What is your name? ")
What is your name? Utku
>>> println($x)
Utku
```