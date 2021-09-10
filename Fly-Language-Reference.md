Fly is:
- High-Level language 
- Multi-Paradigm
- Strongly typed

## Data Types
Fly programs accept different data types which determines what type of value an object can have and what operations can be performed. 

### Numeric

#### Integer
This is a 32bit number type without decimals and can be positive or negative, which means you can store up to 2^32, or 4,294,967,296 unique values, from -2147483648 to 2147483648.

_Syntax:_

```
int a
```

#### Float
This is a 32-bit floating point number type with decimals and can be positive or negative.

_Syntax:_

```
float a
```

#### Boolean
This data type represent a value **true** or **false**. Even if we can consider it as a number (0 or 1) this type of data (only this) permit to use boolean logic operations.

_Syntax:_

```
bool a
```

## Variables
Fly consider variables by different scope levels.

### Local Variable
Is declared into a function and can be accessed only from the function and from child blocks. If you declare a variable without a value it takes the default value of declared type. All number types uses 0 as default value or false for bool. 
You can assign a value to a variable by considering the accept data from type. Each local variable is stack allocated, so born and die with the function.

_Syntax:_

```
{

int c
c = 1

}
```

### Global Variable
Is declared at top level of the source code, it is not contained into a function, can be of all data types, but can be assigned only into a function. You have always a scope and optionally a qualifiers declaration.

```
int g

int f() { ... }

```

## Functions
A function is composed by:
- a scope (public, private or default).
- a type.
- an identifier name.
- possibly empty or comma-separated list of the parameters.
- the body with instructions. 

```
[public|private] [type] [identifier]([parameter1  [, parameter2 ...]]) { 
    [instructions ...]
}
```

### Function declaration
Function declaration permit to define the function and its behavior, this is mandatory to make the function invocable.
The return type in the body must be of the same type of the function type, if the function is void you don't need to return.

```
int do(int a) { 
  return a 
}
```

### Function call
You can call a function by invoking its name, with the correct number, order and type of parameters and (if is not void) by assigning to a var of the correct function type.

```
do(1)
```

### Operations
These are the operations allowed.

#### Arithmetic operations
Description | Operator
--- | --- |
| Add | + 
| Subtract | -
| Multiply | *
| Division | /
| Module | %
| And | &
| Or | \|
| Xor ^
| Shift right | >>
| Shift left | <<
| Increment | ++
| Decrement | --

#### Boolean operations
Description | Operator
--- | --- |
| AND | &&
| OR  | \|\|
| NOT | !

#### Comparations
Description | Operator
--- | --- |
| Equal | ==
| Not equal | !=
| Less than | <
| Less than or equal | <=
| Greater than | >
| Greater than or equal | >=

#### Assignments
Description | Operator
--- | --- |
| Assignment | =
| Sum and assign | +=
| Subtract and assign | -=
| Multiply and assign | *=
| Divide and assign | /=
| Module | %=
| And and assign | &=
| Or and assign | \|=
| Shift left and assign | <<=
| Shift right and assign | >>=
| Xor and assign | ^=

## Flow Control

### Condition

#### If Else

#### Switch Case

### Loop

#### While

#### For

## Namespace

### Imports

### Scopes

### Qualifiers


