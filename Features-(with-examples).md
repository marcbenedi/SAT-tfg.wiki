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
Three encodings are implemented:

### [Tseytin transformation] (https://en.wikipedia.org/wiki/Tseytin_transformation)

```cpp
#include "CnfConverter.h"

Formula f = ...;
Cnf cnf = CnfConverter::tseitin(f);
```

### Extracting primes transformation

```cpp
#include "CnfConverter.h"
#include "BDDConverter.h"

Formula f = ...;
BDD bdd = BDDConverter::convertFormula(f);
Cnf cnf = CnfConverter::convertToCnf(bdd);
```

### Mix transformation

```cpp
#include "MixCNFConverter.h"
#include "BDDConverter.h"

Formula f = ...;

MixCNFConverter m = MixCNFConverter();
m.convert(f);
Cnf result = m.getResult();
```

## Pseudo-Boolean minimisation

### Pseudo-Boolean formula

### Pseudo-Boolean constraint

### Pseudo-Boolean minimisation problem

### Search strategy

### Solver

Declaration of a problem:
```cpp
std::vector< PBConstraint > constraints = {
    PBConstraint(PBFormula({1,5,3,4},{1,2,3,4}),8)
};
PBFormula costFunction({-15,-10,-9,-5},{1,2,3,4});

BinarySearchStrategy bs;
PBMin m = PBMin(constraints, costFunction);
SimpleTimeoutSolver s(5,&bs,m);

std::vector< int32_t > model;
int64_t min;
bool sat = s.run(model,min);
```

## Timeouts

### Simple Timeout Solver

### General Timeout Solver
