## Value definition, and assignment 

#### Value Definition (TODO)
```
    a := 10
```
* 'a' is immutable, and final.
* Value cannot be re-assigned to 'a'


#### Value Assignment 
```
    a = 10
```
* 'a' is mutable.
* Value can be re-assigned to variable 'a'
     
## Function definition, and assignment

#### Function definition
```
   fn plus(a:int, b:int)->int := a + b 
```

* It defines 'plus' function which add 2 parameters.

* '->int' means that this 'plus' function returns 'int' type.

* Function also can be defined as follows.

```
    fn plus(a:int, b:int)->int { 
        return a + b
    } 
```
 
#### Function assignment 

````
    plus = fn (a:int, b:int)->int := a + b
````

* It assigns function reference to 'plus' variable.
* Another function reference which signature is '(a:int, b:int)->int' can be re-assigned to variable 'plus'