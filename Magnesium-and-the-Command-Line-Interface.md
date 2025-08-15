## Magnesium in the the command line interface

### Running Magnesium programs.

In order to execute Magnesium scripts from the command line interface (CLI) you need to call the Magnesium executable. If Magnesium is in your path you can just call it as so:

```
magnesium filename.mg
```

If the Magnesium language exeuctable is not in your shell or system path, you can run it as so on Unix based systems.

```
/path/to/magnesium filename.mg
```

By providing the path of the Magnesium executable as the first command line argument.

### Getting the Magnesium Version

You get get the version of the Magnesium language using any of the two methods specified below:

```
magnesium --version
magnesium -V
```

### Compiling a Magnesium Script into a native executable binary using MagPack

Magnesium scripts can be packaged into native binaries using the MagPack packaging tool. This works by recompiling the Magnesium language source with the contents of the script hardcoded into the executable file. Please note that this feature needs the Nim Language compiler and a valid network connection to work. You can package a file as so:

```
magpack filename.mg
```