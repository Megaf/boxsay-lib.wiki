# Available styles
There are currently 6 different styles available.

## Style Names
boxsay-lib currently support the following box decoration styles:

1. Default, when not specifying a style, which is simply a white space around the message.
2. `boxdoubleline`: A thin double line box.
3. `boxverticalsinglehorizontaldouble`: A box with vertical single lines and double horizontal lines.
4. `boxverticaldoublehorizontalsingle`: A box with double vertical lines and single horizontal line.
5. `boxsingleline`: A Box with a simple single thin line around the message.
6. `boxsolid`: A box made with a thick line around the message.

## Examples
### 1. No style set

```
$ message="This is boxsay-lib" ./boxsay 

  This is boxsay-lib  

```

### 2. `boxdoubleline`
```
$ style=boxdoubleline message="This is boxsay-lib" ./boxsay
╔═══════════════════════╗
║   This is boxsay-lib  ║
╚═══════════════════════╝
```

### 3. `boxverticalsinglehorizontaldouble`

```
$ style="boxverticalsinglehorizontaldouble" message="This is boxsay-lib" ./boxsay 
╒═══════════════════════╕
│   This is boxsay-lib  │
╘═══════════════════════╛
```

### 4. `boxverticaldoublehorizontalsingle`

```
$ style="boxverticaldoublehorizontalsingle" message="This is boxsay-lib" ./boxsay
╓──────────────────────╖
║  This is boxsay-lib  ║
╙──────────────────────╜
```

### 5. `boxsingleline`
![image](https://user-images.githubusercontent.com/6201512/161445808-07ee95a2-ba68-465a-b452-38ce97df421c.png)

```
$ style="boxsingleline" message="This is boxsay-lib" ./boxsay
┌──────────────────────┐
│  This is boxsay-lib  │
└──────────────────────┘
```

### 5. `boxsolid`
![image](https://user-images.githubusercontent.com/6201512/161445821-94f53710-88d6-4c30-baf8-d602dc3e95dc.png)

```
$ style="boxsolid" message="This is boxsay-lib" ./boxsay
█▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀█
█  This is boxsay-lib  █
█▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄█
```

# Notes
You don't need to define the style for every single message, setting style to a style name once at the beginning of the script is enough.

### Tips
You can use the “thin” styles for normal/info messages and the box solid for errors and warnings.