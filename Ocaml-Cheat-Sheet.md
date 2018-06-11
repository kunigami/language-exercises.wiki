# Debugging

## With printf
    
    let x = some_expression in
    let () = Printf.printf "contents of x: %d\n" x
    in x

# Modules

## Syntax

### Modules without signature

    module MyModule = struct
      (* Definitions *)
    end

### Modules with signature

    module MyModule : sig 
      (* Signature definitions *)
    end = struct
      (* Definitions *)
    end

Alternatively, if the signature is defined externally:

    module type MyModuleSignature = sig
      (* Signature definitions *)
    end

It can then be used as

    module type MyModule: MyModuleSignature = struct
      (* Definitions *)
    end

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

# Piping function

    let f a b = a + b in
    let g a b = a * 2
    (* Piping f -> g *)
    let r = 1 |> f 3 |> g 2
    (* Equivalent to *)
    let r0 = 1 in
    let r1 = f 3 r0 in
    let r = g 2 r1

# Records

Type

    {
      field1: string;
      field2: 'a list;
    }

Creation

    {
      field1 = 'abc';
      field2 = ['a']
    }

Destructive assignment

    {
      field1 = field1VarName
    }

Short notation

    {
      field1 (* Bound to var name called field1 *)
    }

# Exceptions

Defining:

    exception My_exception

Throwing:

    raise My_exception

# Compiling

Syntax:

    ocamlfind ocamlc -o <output name> -package <package 1> -package <package 2> -linkpkg -g <file 1>.ml ... <file n>.ml

Note: `<file 1>.ml` ... `<file n>.ml` must be listed in dependency order. That is, if a file A depends on another file B, then file B has to be listed before A.