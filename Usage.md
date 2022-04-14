# Usage of boxsay-lib

Using boxsay-lib to display a message from your script is as simple as using a normal `printf` or `echo` command. But you use instead boxsay command after setting the message and style by use of variables.

The main difference is that you define the message to be displayed by using a local variable to store a string. And you can also choose among a few of styles or just use the default which is an invisible box of spaces around the text.

## Installing this library

All you have to do is adding boxsay-lib to the same directory where you intend your shell script to run from.

Then, from your shell script, you can send the text messages to this library by setting the variable `$message` to the string you want to be displayed.

### Example 1

In this basic shell script we use the lib, by calling it, to show a message.
```
#!/bin/bash

# My amazing shell script.
# Showing a regular message with the usual echo command.
echo "Starting Script."

# Showing a message using boxsay-lib
message="Message using boxsay-lib!!" ./boxsay

# Using a simple echo again to indicate the end of the script.
echo "Script ended."
```

#### Output 1

```
Starting Script.

  Message using boxsay-lib

Script ended.
```

### Example 2
Now, we select one of the included styles by setting the variable `$style` to the name of the style we want. In this case, just a solid box around the message.
```
#!/bin/bash

# My amazing shell script.
# Showing a regular message with the usual echo command.
echo "Starting Script."

# Showing a message using boxsay-lib
style=boxsolid message="Message using boxsay-lib!!" ./boxsay

# Using a simple echo again to indicate the end of the script.
echo "Script ended."
```

#### Output 2

```
Starting Script.
█▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀█
█  Message using boxsay-lib  █
█▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄█
Script ended.
```