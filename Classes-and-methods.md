## BDDConverter

```cpp
static BDD convertFormula(Formula const & boolFunc)
```
Converts the given *Formula* to a *BDD*.

## BinarySearchStrategy

```cpp
BinarySearchStrategy()
```

```cpp
void init(const PBMin & problem) override
```
Initializes the algorithm, must be called before *loop()* and *end()*.
PBMin problem defines the problem to be solved.

```cpp
void loop(void (Solver::*solve)(std::vector< int32_t > &, const std::vector< std::vector< int32_t > > &, bool &),std::vector< int32_t > & model, int64_t & min, bool &sat, Solver *solver, const PBMin & problem)override
```
This function executes the binary search algorithm.
Must be executed between *init()* and *end()*
- solve : function which takes 3 arguments (model, cnf, sat) and solves the given cnf storing the assignment in *model* and storing in *sat* its satisfiability
- model : a structure where model will be stored
- min : a int64_t where the minimum value for the cost function will be stored
- sat : a boolean where the satisfiability of the problem will be stored
- solver : the solver used to solve this problem
- problem : the problem to be solved

```cpp
void end() override;
```
Finishes the execution of this class, in this implementation it does nothing. Must be called after *loop()*

## BoolFunc
This class should not be called by the user because it is designed as an internal class. See Formula for more information.

```cpp
BoolFunc()
```

```cpp
BoolFunc(const std::string & name)
```
Builds a Boolean formula of the type *NOD_ID* identified by *name*.

```cpp
BoolFunc(NodeType param_type, Formula const & param_child)
```

```cpp
BoolFunc(NodeType param_type, Formula const & left, Formula const & right)
```

```cpp
BoolFunc(NodeType param_type, Formula const & left, Formula const & right, int param_value)
```

```cpp
NodeType getType() const
```

```cpp
int getValue() const
```

```cpp
const Formula getChild1() const
```

```cpp
const Formula getChild2() const
```

```cpp
void setType(NodeType t)
```

```cpp
void setValue(int v)
```

```cpp
void setChild1(Formula const & c)
```

```cpp
void setChild2(Formula const & c)
```


## Formula

```cpp
static Formula newNot(Formula const & f)
```
Returns a new Formula which is equivalent to *not f*. The use of operators is more recommendable than this function.

```cpp
static Formula newAnd(Formula
        const & a, Formula
        const & b)
```
Returns a new Formula which is equivalent to *a and b*. The use of operators is more recommendable than this function.

```cpp
static Formula newOr(Formula
        const & a, Formula
        const & b)
```
Returns a new Formula which is equivalent to *a or b*. The use of operators is more recommendable than this function.

```cpp
static Formula newXor(Formula
        const & a, Formula
        const & b) ;
```
Returns a new Formula which is equivalent to *a xor b*. The use of operators is more recommendable than this function.

```cpp
static Formula newLit(std::string var_name)
```
Returns a new Formula which represents a Boolean variable identified by *var_name*

```cpp
void print(int level=0) const
```
Print the Formula as a tree. Useful for debugging.

```cpp
Formula operator!(Formula const & f)
```
Returns a new Formula which is equivalent to *not f*

```cpp
Formula operator~(Formula const & f)
```
Returns a new Formula which is equivalent to *not f*

```cpp
Formula operator & (Formula const & a, Formula const & b)
```
Returns a new Formula which is equivalent to *a and b*

```cpp
Formula operator * (Formula const & a, Formula const & b)
```
Returns a new Formula which is equivalent to *a and b*

```cpp
Formula operator | (Formula const & a, Formula const & b)
```
Returns a new Formula which is equivalent to *a or b*

```cpp
Formula operator + (Formula const & a, Formula const & b)
```
Returns a new Formula which is equivalent to *a or b*

```cpp
Formula operator ^ (Formula const & a, Formula const & b)
```
Returns a new Formula which is equivalent to *a xor b*

```cpp
Formula operator += (const Formula & lhs, const Formula & rhs)
```
The Formula *lhs* becomes *lhs or rhs*

```cpp
Formula operator *= (const Formula & lhs, const Formula & rhs)
```
The Formula *lhs* becomes *lhs and rhs*

```cpp
Formula operator ^= (const Formula & lhs, const Formula & rhs)
```
The Formula *lhs* becomes *lhs xor rhs*

## Clause

```cpp
Clause()
```

```cpp
Clause(int n, ...)
```
Initializes the class with n literals
- n : the number of literals in the clause
- ... : an array of literals of size *n*

```cpp
void addVar(int v)
```

```cpp
void print() const
```

```cpp
std::string picosat() const
```
Prints the Clause in [Picosat](http://fmv.jku.at/picosat/) format

```cpp
void clear()
```

```cpp
int getNumVars() const
```

```cpp
int getVar(int i) const
```
Returns the variable at position *i*

## Cnf

```cpp
Clause getClause(int i) const
```

```cpp
int getClauseNumber() const
```

```cpp
int getNumVars() const
```

```cpp
void addClause(Clause const & clause)
```

```cpp
void addCnf(Cnf const & param)
```

```cpp
void addUnsat()
```
Adds the [empty clause] to the Cnf

[empty clause]: https://en.wikipedia.org/wiki/Clause_(logic)#Empty_clauses

```cpp
void print() const
```

```cpp
std::string picosat() const
```
String representing the Cnf in Picosat format


```cpp
void clear()
```


## CnfConverter

```cpp
static Cnf tseitin(Formula const & boolFunc)
```
Generates a cnf equisatisfiable with the boolfunc using the [tesitin transformation](https://en.wikipedia.org/wiki/Tseytin_transformation)
- boolFunc : a Formula

Returns a Cnf equisatisfiable with the *boolFunc*

```cpp
static Cnf convertToCnf(const BDD & bdd)
```
Converts the BDD into a CNF
- bdd : a BDD

Returns a Cnf equisatisfiable with the *bdd*


## GeneralTimeoutSolver

```cpp
GeneralTimeoutSolver(int seconds, SearchStrategy *p_searchStrategy, const PBMin & p_pbmin)
```
Creates an object
- seconds : maximum timeout
- p_searchStrategy : search strategy used to find the minimum value for the cost function
- p_pbmin : problem to be solved


```cpp
virtual bool run(std::vector< int32_t > & model, int64_t & min) override
```
Solves the problem
- model : vector where the *model* will be stored
- min : int where the minimum value for the cost function will be stored

Retruns *true* if the problem is satisfiable. *False* otherwise


## LinearSearchStrategy

```cpp
LinearSearchStrategy()
```

```cpp
void init(const PBMin & p) override
```

```cpp
void loop(void (Solver::*solve)(std::vector< int32_t > &, const std::vector< std::vector< int32_t > > &, bool &),std::vector< int32_t > & model, int64_t & min, bool &sat, Solver *solver, const PBMin & problem)override
```

```cpp
void end() override
```


## MixCNFConverter

```cpp
Cnf getResult()
```

```cpp
void clear()
```

```cpp
void convert(Formula const & f)
```

```cpp
void setValueCover(int i)
```

```cpp
bool worthToConvert(BDD const & bdd)
```


## PBConstraint

```cpp
PBConstraint(const PBFormula & formula, int64_t k)
```

```cpp
PBFormula getPBFormula() const
```

```cpp
int64_t getK()
```

```cpp
void encode(std::vector< std::vector< int32_t > > & cnf, int32_t & firstFreshVariable)
```

```cpp
void setK(int64_t p_k)
```


## PBFormula

```cpp
PBFormula(const std::vector< int64_t > & weights, const std::vector< int32_t > & literals)
```

```cpp
std::vector< int64_t > getWeights() const
```

```cpp
std::vector< int32_t > getLiterals() const
```

```cpp
void addPair(int64_t weight, int32_t literal)
```


## PBMin

```cpp
PBMin(std::vector<PBConstraint> p_constraints, PBFormula p_costFunction)
```

```cpp
std::vector<PBConstraint> getConstraints() const
```

```cpp
PBFormula getCostFunction() const
```

```cpp
int32_t getFirstFreshVariable() const
```

```cpp
int64_t getCostFunctionMax() const
```

```cpp
int64_t getCostFunctionMin() const
```


## SatSolver

```cpp
static void solve(Cnf cnf)
```

```cpp
static std::string solve2(Cnf cnf)
```


## SearchStrategy

```cpp
virtual void init(const PBMin & problem) = 0
```

```cpp
virtual void loop(void (Solver::*solve)(std::vector< int32_t > &, const std::vector< std::vector< int32_t > > &, bool &),std::vector< int32_t > & model, int64_t & min, bool &sat, Solver *solver, const PBMin &problem) = 0
```

```cpp
virtual void end() = 0
```


## SimpleTimeoutSolver

```cpp
SimpleTimeoutSolver(int seconds, SearchStrategy *p_searchStrategy, const PBMin & p_pbmin)
```

```cpp
virtual void solver(std::vector< int32_t > & model, const std::vector< std::vector< int32_t > > & cnf, bool & sat) override
```


## Solver

```cpp
Solver(SearchStrategy *p_searchStrategy, const PBMin & p_pbmin)
```

```cpp
virtual bool run(std::vector< int32_t > & model, int64_t & min)
```

```cpp
virtual void solver(std::vector< int32_t > & model, const std::vector< std::vector< int32_t > > & cnf, bool & sat)
```

```cpp
virtual bool hasTimeoutOccurred()
```


## VarsManager

```cpp
static VarsManager* getInstance()
```

```cpp
int newId(const std::string & name  = "")
```

```cpp
void freeId(int id)
```

```cpp
int getLastId()
```

```cpp
void setLastId(int n)
```

```cpp
void storeCuddWithId(int cudd, int id)
```

```cpp
int getIdFromCudd(int cudd)
```

```cpp
int getCuddFromId(int id)
```

```cpp
BDD bddVar()
```

```cpp
BDD bddVar(int i)
```

```cpp
DdManager* getCuddMgr()
```

```cpp
int getNumIds()
```

```cpp
void clearInstance()
```
