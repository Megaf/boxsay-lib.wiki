# Available styles
There are currently 6 different styles available.

## Style Names
1. Default, when not specifying a style, which is simply a white space around the message.
2. `boxdoubleline`: A thin double line box.
3. `boxverticalsinglehorizontaldouble`: A box with vertical single lines and double horizontal lines.
4. `boxverticaldoublehorizontalsingle`: A box with double vertical lines and single horizontal line.
5. `boxsingleline`: A Box with a simple single thin line around the message.
6. `boxsolid`: A box made with a thick line around the message.

## Examples
### 1. No style set
```
$ message="This is BoxTextLib.sh" ./BoxTextLib.sh 

  This is BoxTextLib.sh  

```

### 2. `boxdoubleline`
```
$ style=boxdoubleline message="This is BoxTextLib.sh" ./BoxTextLib.sh 
╔═════════════════════════╗
║  This is BoxTextLib.sh  ║
╚═════════════════════════╝
```
### 3. `boxverticalsinglehorizontaldouble`
```
$ style="boxverticalsinglehorizontaldouble" message="This is BoxTextLib.sh" ./BoxTextLib.sh 
╒═════════════════════════╕
│  This is BoxTextLib.sh  │
╘═════════════════════════╛
```

### 4. `boxverticaldoublehorizontalsingle`
```
$ style="boxverticaldoublehorizontalsingle" message="This is BoxTextLib.sh" ./BoxTextLib.sh 
╓─────────────────────────╖
║  This is BoxTextLib.sh  ║
╙─────────────────────────╜
```

### 5. `boxsingleline`
```
$ style="boxsingleline" message="This is BoxTextLib.sh" ./BoxTextLib.sh 
┌─────────────────────────┐
│  This is BoxTextLib.sh  │
└─────────────────────────┘
```

### 5. `boxsolid`
```
$ style="boxsolid" message="This is BoxTextLib.sh" ./BoxTextLib.sh 
█▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀█
█  This is BoxTextLib.sh  █
█▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄█
```

# Notes
You don't need to define the style for every single message, setting style to a style name once at the beginning of the script is enough.

### Tips
You can use the “thin” styles for normal/info messages and the box solid for errors and warnings.