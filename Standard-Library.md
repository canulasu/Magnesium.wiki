## Built In Modules and the Standard Library

The Magnesium language includes a very basic standard library (set of built in modules meant to facilitate the production of code and improve the quality of life of the developers.) These modules are mostly written in the Nim programming language but can be, and are encouraged to be used in production level Magnesium code. Below is a basic summary of each module and its built in commands.

### os
The os module is a very fundamental part of the Magnesium Language standard library. It includes various function listed below with their usages:

os.new(filename) // This created a new empty file into the working directory (folder). filename needs to be a string, feel free to pass variable shortcuts.
os.write(filename, contents) // This creates (if not existing) a new file and writes the contents variable (string) into it.

os.home() // can be used in use cases where a variable needs to dynamically contain the home folder of the user.


### Time
Time is another basic module of the standard library. It currently includes multiple functions that are fundamental for working with time. The functions are specified below:

time.sleep(seconds) // sleeps for the desired amount of seconds

### Math
The math module is a useful module for working with math. It provides multiple variables such as:

math.pi() // is equal to 3.141592653589
