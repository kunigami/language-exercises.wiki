# Compiling

Syntax:

    ocamlfind ocamlc -o <output name> -package <package 1> -package <package 2> -linkpkg -g <file 1>.ml ... <file n>.ml

Note: `<file 1>.ml` ... `<file n>.ml` must be listed in dependency order. That is, if a file A depends on another file B, then file B has to be listed before A.