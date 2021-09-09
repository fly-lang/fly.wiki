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

f() { ... }

```

## Functions

### Operations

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


