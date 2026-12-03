# how to structure a program in SeaS
## example:
```
. cfg pname "your program name here"
. cfg entryp "main"

& main (
  # your program will be here!
) 
```
### break down
> the first line ``. cfg name "your program name here"``, sets the program name to whatever is in the
quotes, or you can do ``. cfg name program``, if your name is a single token, aka on word.

> the second line ``. cfg entryp "main"``, sets the program's entry point function. 99% of the time you should keep it as 'main'.
like the other, it can be without quotes if its a single token, like this: ``. cfg entryp main``

Congrats, you wrote your first SeaS program... that does nothing LOL, but runs!
