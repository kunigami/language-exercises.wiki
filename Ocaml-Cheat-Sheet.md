# Functions

## Named parameters

    let div ~a ~b = float a /. float b;;
    div ~b:10 ~a:2   

## Lambda functions

    fun x -> 2*x
    
    (* Example *)
    List.map (fun x -> 2*x) ls

# Lists

Standard reference: https://caml.inria.fr/pub/docs/manual-ocaml/libref/List.html

Splitting a list into the first element and the rest of the list:

    let x::xs = [1; 2; 3]

Concatenate 2 lists:

    let l = l1 @ l2

# Compiling

Syntax:

    ocamlfind ocamlc -o <output name> -package <package 1> -package <package 2> -linkpkg -g <file 1>.ml ... <file n>.ml

Note: `<file 1>.ml` ... `<file n>.ml` must be listed in dependency order. That is, if a file A depends on another file B, then file B has to be listed before A.