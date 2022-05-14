Welcome to the terminal wiki!

# terminal class:
the terminal class
#### new terminal (terminalel, row = 10, column = 10)
create a new terminal
- terminalel: the terminal element
- row: the row number
- column: the column number
```js
myTerminal = new terminal(document.querySelector("terminal"), 10, 10);
```

#### terminal.clear ()
clear the terminal
```js
myTerminal.clear();
```

#### terminal.clearfromcursor ()
clear the terminal from the cursor
```js
myTerminal.clearfromcursor();
```

#### terminal.cleartoend ()
clear the terminal to the end
```js
myTerminal.cleartoend();
```

#### terminal.setcursor (x, y)
set the cursor position
- x: the x position
- y: the y position
```js
myTerminal.setcursor(10, 10);
```

#### terminal.chartable (x,y,char)
set a single character in the terminal at the given position
- x: the x position
- y: the y position
- char: the character
```js
myTerminal.chartable(10, 10, "a");
```

#### terminal.setcolorbg (color = "#222")
set the background color of the future characters
- color: the color
```js
myTerminal.setcolorbg("#222");
```

#### terminal.setcolorfg (color = "#fff")
set the foreground color of the future characters
- color: the color
```js
myTerminal.setcolorfg("#fff");
```

#### terminal.putchar (char)
put a single character in the terminal
> include the escape sequence
- char: the character
```js
myTerminal.putchar("a");
```

#### terminal.puts (text)
put a string in the terminal
- text: the string
```js
myTerminal.puts("Hello World!");
```

#### terminal.printf (text, ...args)
put a formatted string in the terminal
- text: the string
- ...args: the arguments
```js
myTerminal.printf("%s %s %s\n", "Hello", "World", "!");
```

# input class:
create a new input
#### new input (terminal)
- terminal: the terminal class
```js
myInput = new input(myTerminal);
```

#### input.show (n = 0)
show the input in the terminal
- n: I can't explain: see the code
```js
myInput.show(0);
```

#### input.oncursormove ()
the cursor move event
> !!! don't modify this function !!!

#### input.addinput (str)
add a string to the input
- str: the string
```js
myInput.addinput("a");
```

#### input.delinput ()
delete the character at the cursor
```js
myInput.delinput();
```

#### input.cleainput ()
clear the input
```js
myInput.cleainput();
```

#### input.key (e)
the keydown event
> !!! don't modify this function !!!

#### input.onsend (input)
the send event
```js
myInput.onsend(function(input) {
    console.log(input);
});
```

#### input.onkey (e)
the keydown event
```js
myInput.onkey(function(e) {
    // e is the onkeydown event
    console.log(e);
});
```