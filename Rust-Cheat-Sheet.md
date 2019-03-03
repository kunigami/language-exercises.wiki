### Basic types

#### Arrays

* Fixed size

.


    // Initialize array
    let arr: [i32; 3] = [1, 2, 3];
    let arr: [i32; 10] = [0; 10];

#### Bool

type: `bool`, values: `true | false`

#### String

* Easiest way is to use the `format!` macro.

https://stackoverflow.com/questions/30154541/how-do-i-concatenate-strings?utm_medium=organic&utm_source=google_rich_qa&utm_campaign=google_rich_qa

#### Struct

    struct Tree {
      guess: Vec<i32>,
      children: Vec<Tree>,
    }

#### Tuple

    let tup: (i32, String) = (64, "hello")
    // Can be accessed in the . notation
    tup.0 // 64
    tup.1 // "hello"

### Functions

* Rust doesn't support default arguments

.

    fn myFun(arg1: i32, arg2: i32) -> i32 {
    }
    
    
### Conditional

    if n < 0 {
      print!("{} is negative", n);
    } else if n > 0 {
      print!("{} is positive", n);
    } else {
      print!("{} is zero", n);
    }

### Loops

    for i in 0..3 {
      println!("{}", i);
    }
    
### Bit operations

`!` is the counterpart of `~`

### Data structures

#### Vec - dynamic sized list

    // Initializing
    let mut vec = Vec::new();
    // Inserting
    vec.push(1);
    
    // Map over vector
    let u = vec![1, 2, 3];
    let v: Vec<_> = u.iter().map(f).collect();
    
    // Length
    vec.len()
    
    // Iterating over a vector
    for item in vec.iter() {
      ...
    }

#### String - variable length characters

	  // Empty string
	  let mut empty_string: String = "".to_owned();