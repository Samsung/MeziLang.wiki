## Value definition, and assignment 

#### Value Definition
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
* Value can be re-assigned to 'a'
     
## Function definition, and assignment

#### Function definition
```
   fn plus(a:int, b:int)->int := a + b 
```

* It defines 'plus' function which add 2 parameters.


#### Function assignment 

````
    plus = fn (a:int, b:int)->int := a + b
````

* It assigns function reference to 'plus' variable.