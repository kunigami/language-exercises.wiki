## Comments

The `#` character starts a comment for the current line

## Blocks of code

R has the concept of blocks of code delimited by curly braces: `{}`. One important observation is that it returns the result of the last expression. Example:

    > c <- {
      a = 3 + 7;
      b = a + 1;
    }
    > c
    [1] 11

## Reading from file

    outcomeTable <- read.csv(
      '/absolute/path/filename.csv',
      colClasses = "character"
    )
