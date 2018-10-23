## BDDConverter

```cpp
static BDD convertFormula(Formula const & boolFunc)
```


## BinarySearchStrategy

```cpp
BinarySearchStrategy()
```

```cpp
void init(const PBMin & problem) override
```

```cpp
void loop(void (Solver::*solve)(std::vector< int32_t > &, const std::vector< std::vector< int32_t > > &, bool &),std::vector< int32_t > & model, int64_t & min, bool &sat, Solver *solver, const PBMin & problem)override
```

```cpp
void end() override;
```

## BoolFunc

```cpp
BoolFunc()
```

```cpp
BoolFunc(const std::string & name)
```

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

```cpp
static Formula newAnd(Formula
        const & a, Formula
        const & b)
```

```cpp
static Formula newOr(Formula
        const & a, Formula
        const & b)
```

```cpp
static Formula newXor(Formula
        const & a, Formula
        const & b) ;
```

```cpp
static Formula newLit(std::string var_name)
```

```cpp
void print(int level=0) const
```

```cpp
Formula operator!(Formula const & f)
```

```cpp
Formula operator~(Formula const & f)
```

```cpp
Formula operator & (Formula const & a, Formula const & b)
```

```cpp
Formula operator * (Formula const & a, Formula const & b)
```

```cpp
Formula operator | (Formula const & a, Formula const & b)
```

```cpp
Formula operator + (Formula const & a, Formula const & b)
```

```cpp
Formula operator ^ (Formula const & a, Formula const & b)
```

```cpp
Formula operator += (const Formula & lhs, const Formula & rhs)
```

```cpp
Formula operator *= (const Formula & lhs, const Formula & rhs)
```

```cpp
Formula operator ^= (const Formula & lhs, const Formula & rhs)
```


## Clause

```cpp
Clause()
```

```cpp
Clause(int n, ...)
```

```cpp
void addVar(int v)
```

```cpp
void print() const
```

```cpp
std::string picosat() const
```

```cpp
void clear()
```

```cpp
int getNumVars() const
```

```cpp
int getVar(int i) const
```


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

```cpp
void print() const
```

```cpp
std::string picosat() const
```

```cpp
void clear()
```


## CnfConverter

```cpp
static Cnf tseitin(Formula const & boolFunc)
```

```cpp
static Cnf convertToCnf(const BDD & bdd)
```


## GeneralTimeoutSolver

```cpp
GeneralTimeoutSolver(int seconds, SearchStrategy *p_searchStrategy, const PBMin & p_pbmin)
```

```cpp
virtual bool run(std::vector< int32_t > & model, int64_t & min) override
```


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
