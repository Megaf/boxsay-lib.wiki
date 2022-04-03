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
![image](https://user-images.githubusercontent.com/6201512/161446786-e208937d-c6f9-429b-975c-0439494a4821.png)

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
![image](https://user-images.githubusercontent.com/6201512/161445743-2a4338ee-eb39-4224-945e-c27e27242d2a.png)

### 3. `boxverticalsinglehorizontaldouble`
![image](https://user-images.githubusercontent.com/6201512/161445773-b7cd14a6-7b2c-4db4-b13e-5223e5b5d029.png)

```
$ style="boxverticalsinglehorizontaldouble" message="This is BoxTextLib.sh" ./BoxTextLib.sh 
╒═════════════════════════╕
│  This is BoxTextLib.sh  │
╘═════════════════════════╛
```

### 4. `boxverticaldoublehorizontalsingle`
![image](https://user-images.githubusercontent.com/6201512/161445795-69fabb08-79c6-45ba-a655-8bbadeef4671.png)

```
$ style="boxverticaldoublehorizontalsingle" message="This is BoxTextLib.sh" ./BoxTextLib.sh 
╓─────────────────────────╖
║  This is BoxTextLib.sh  ║
╙─────────────────────────╜
```

### 5. `boxsingleline`
![image](https://user-images.githubusercontent.com/6201512/161445808-07ee95a2-ba68-465a-b452-38ce97df421c.png)

```
$ style="boxsingleline" message="This is BoxTextLib.sh" ./BoxTextLib.sh 
┌─────────────────────────┐
│  This is BoxTextLib.sh  │
└─────────────────────────┘
```

### 5. `boxsolid`
![image](https://user-images.githubusercontent.com/6201512/161445821-94f53710-88d6-4c30-baf8-d602dc3e95dc.png)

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