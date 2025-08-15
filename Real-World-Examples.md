## Example Magnesium Scripts

#### Example 1: Basic Shell Wrapper

```
include os

var check = 1

println("Basic Magnesium Shell Wrapper")
println("")

while check = 1 {
    var command = ask(">>> ")
    os.system($command)
}
```

#### Example 2: Text Input and If Statements

```
include time

var confirmation = ask("Is today your birthday? ")

if $confirmation = "yes" {
    println("Then I have a surprise for you!")
    println("Loading")

    time.sleep(1)
    print(".")
    time.sleep(1)
    print(".")
    time.sleep(1)
    print(".")
    time.sleep(1)

    println("Happy birthday!")
}
```

#### Example 3: Creating a New File Based on User Input

```
include os

var filename = ask("Enter filename >>> ")
var contents = ask("Enter file contents >>> ")

if filename = "" {
    exit()
}

if contents = "" {
    exit()
}

os.new(filename, contents)
```