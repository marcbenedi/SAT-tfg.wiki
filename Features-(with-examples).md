## Boolean formulae

This feature allows the representation of Boolean formulas.
The class BoolFunc is the one with this responsibility.
```cpp
#include "BoolFunc.h"

Formula a = BoolFunc::newLit("a");
```
This creates a Boolean formula with one literal, *a*.
*To manipulate Boolean formulae always use Formula. BoolFunc is only used to declare literals.*

```cpp
#include "BoolFunc.h"

Formula a = BoolFunc::newLit("a");
Formula f = !a;
```
This creates a Boolean formula f=not a.

As you can see, the operator can be used to build formulas.
Currently, the supported operators are: NOT, AND, and OR. (XOR in progress).

```cpp
#include "BoolFunc.h"

Formula a = BoolFunc::newLit("a");
Formula b = BoolFunc::newLit("b");
Formula f = a*b; //AND
f = a+b; //OR
a += b; // a = a + b
a *= b; //a = a * b
```

## CNF encodings

## Pseudo-Boolean minimisation

## Timeouts
