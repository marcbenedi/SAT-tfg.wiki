Welcome to the SAT-tfg wiki!

For downloading and installing see [README.md](https://github.com/marcbenedi/SAT-tfg/blob/master/README.md) file.

For full documentation check the thesis document.

## Quick example
Follow these steps in order to create, compile and execute a simple program.

Create a file named *main.cpp*
```cpp
#include "BoolFunc.h"
#include "CnfConverter.h"

int main () {
  Formula a = BoolFunc::newLit("a");
  Formula b = BoolFunc::newLit("b");

  Formula c = a + b;
  Cnf tseitin = CnfConverter::tseitin(c);
  tseitin.print();
}
```
This program converts *c* into a *CNF* using the *Tseitin* transformation. The output will be
```
3 -1
3 -2
1 2 -3
3
```

## How to compile and execute

The fastest way to compile the file is placing it inside the library folder such as *SAT-tfg/main.cpp*

Then execute
```bash
make main
```
This command compiles, links and executes the program.
Alternatively, this three steps can be executed separately:
```bash
make compile_main
make link_main
./main
```
