Welcome to the Python-Core wiki!

***

# Basic Python

***
IDLE is an editor. It includes Interactive Shell(>>>) and File Editor.

### Expression
_Expression_ is the most basic kind of programming instruction in the Python language.  

**Expression = values + operators**  

Expressions always _evaluate_ - reduce down to a single value.  

### Operators:
+\
-\
*\    \# note that multiplication is done with an asterisk * not with x  
\    
% 

### Order of operations:
1) Parentheses
2) Multiplication / Division
3) Addition / Substruction

### Data Types
A _data type_ is a category of value and every value belongs to exactly one data type.
* Integer
* Float
* String
* Boolean  
 
Like any other value, Boolean values are used in expressions and can be stored in variables(1). If you don’t use the proper case(2) or you try to use True and False for variable names(3), Python will give you an error message.  

`>>> spam = True     # (1)`  
`>>> spam`  
`True`  
`>>> true            # (2)`  
`Traceback (most recent call last):`  
`  File "<stdin>", line 1, in <module>`  
`NameError: name 'true' is not defined`  
`>>> True = 2 + 2    # (3)`  
`  File "<stdin>", line 1`  
`SyntaxError: can't assign to keyword`  
`>>> `  

Concatenation joins the string together.  
String Replication  
`"Hello" + "!" * 3` output will be `'Hello!!!'` 

### Variables

Overwriting the variable - new value is assigned  

If a Python instruction evaluates to a single value - its an expression. If it doesn't - its statement. 


### Function
_Functions_ are mini-programs in your program.  

Values passed to functions are called _arguments_.

The execution starts at the top and moves down.  

The print() function displays the string value inside the parentheses on the screen.  

The input() function waits for the user to type some text on the keyboard and press ENTER.  
Input function always returns a string value.  

The len() function takes a string value (or a variable containing a string) and returns an integer value of the string's length.  

int(), str() and float() converts values' data type 

 
 


