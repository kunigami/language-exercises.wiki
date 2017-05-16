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

## Functions

Functions are defined anonymously and can be assigned to. R returns the last statement (the return keyword is optional).

    > f <- function (x) {
    x + 1;
    }
    > f(1)
    [1] 2

Functions in R can take default values and named arguments. For example:

    > f <- function (a, b=2) {
    a + b;
    }
    > f(3)
    [1] 5
    > f(b=3, a=3)
    [1] 6

## Modules

Require module (e.g. `dplyr`):

    require(dplyr)

## Reading from file

    outcomeTable <- read.csv(
      '/absolute/path/filename.csv',
      colClasses = "character"
    )
