Welcome to the haskell-playground wiki!

= Conditionals = 

if <exp> then <exp> else <exp>

Example:

    collatz n = if even n then n \`div\` 2 else 3*n + 1