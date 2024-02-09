# Colour24

```
  colour24 stores colour/formatting information
  required for ANSI escape codes.

  24-bit ANSI uses the following format of escape sequence

  \033[38 (FOREGROUND); [COLOUR SPACE ID...]; [R]; [G]; [B];
       48 (BACKGROUND); [COLOUR SPACE ID...]; [R]; [G]; [B] m

  For example: "\033[38;2;255;255;255m" will produce white colour text,
           and "\033[48;2;100;100;100m" will produce grey colour background.

  For more info check out:
  https://en.wikipedia.org/wiki/ANSI_escape_code#24-bit

  format[0-3] store foreground style + RGB values
  format[4-7] store foreground style + RGB values
```

# Math24

```
  math24(colour24 colour, colour24 colour1, colour24 colour2);

  The function takes 3 colour24's:
    colour      to store output
    colour1     first oprand
    colour2     second oprand

  1 colour_math enum:
    operation   tells math24 which operation to perform.
                Possible operations:
                  ADD, SUBTRACT, MULTIPLY, DIVIDE, MIX,
                  LIGHTEN, DARKEN

  and a float:
    blend       similar to editing applications blend
                controls the "opacity" of the second colour
                ranges from 0.0-1.0

  OPERATIONS:
    All operations ignore colour spaces. i.e. FCID, BCID elements.
    The resultant is always stored in "colour24 colour."
    Results are clipped 0 to 255 if they go below 0 or exceed 255.

    ADD         adds all elements of operands (and stores in colour)
    SUBTRACT    subtract colour2 from colour1
    MULTIPLY    multiply after normalizing the colours
    DIVIDE      divide colour1 from colour2
    MIX         interpolate between two colours
                'blend = 0' will purely give colour1
                'blend = 1' will purely give colour2
    LIGHTEN     pick the highest of two colours for each element
    DARKEN      pick the lowest of two colours for each element
```