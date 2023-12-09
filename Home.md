The following page serves as a documentation for the LieAlgebras package for SymPy.
### Files
The package consists of the following files:
* **LieAlgebra.py** - definition of LieAlgebra class, an elementary class for defining arbitrary finite-dimensional Lie algebras and performing calculations in them.
* **UEA.py** - definition of UEA class, allowing calculations in universal enveloping algebras of Lie algebras.
* **utils.py** - miscellaneous technical functions.
* **tests.py** - testing script for attached examples. Run it with `python tests.py` command from the command line. Outputs basic information of the example algebras - their dimensions, dimensions of solvable radical, nilradical, length of lower central series and derived series.
* **examples/** - directory containing nine example Lie algebras.

## LieAlgebra class
Every LieAlgebra class instance object represents a finite-dimensional Lie algebra. To create said object, you have to provide:
* a list of objects of class `sympy.Symbol` with parameter `commutative=False`; this yields a list of noncommutative, linearly idependent n symbols which will serve as an ordered basis of the Lie algebra,
* a list of 2-tuples of the form `([x,y], expr)` where `x` and `y` are symbols belonging to the aforementioned list and `expr` is the Lie bracket definition of [x,y]. The constructor will automatically declare [y,x] to be `-expr`. The Lie bracket has to satisfy Jacobi identity. If it fails to do so, an exception will be risen and the LieAlgebra object will not be constructed.

Alternatively, you can use the following static method of the LieAlgebra class:
* `gl(n)` which constructs gl(n) general linear Lie algebra with respect to the standard basis where n is the matrix dimension.
* `fromFile(f)` which will load a Lie algebra file. The file has to be of the same format as in the _examples/_ folder.

**Example**
```python
>>> from sympy import *
>>> from LieAlgebra import *
>>> x=[Symbol("x_"+str(i+1), commutative=False) for i in range(5)]
>>> consts = [
    ([x[0],x[1]], 0), ([x[0],x[2]], 0), ([x[0],x[3]], 0),
    ([x[0],x[4]], -x[0]),  ([x[1],x[2]], 0), ([x[1],x[3]], x[0]),
    ([x[1],x[4]], 0), ([x[2],x[3]], x[1]), ([x[2],x[4]], x[2]),
    ([x[3],x[4]], -x[3])]
>>> L = LieAlgebra(x, consts)
>>> print(L)
Lie algebra <x_1, x_2, x_3, x_4, x_5, >
```
### Attributes
The following attributes might be of interest of the user:

| Attribute  | Meaning |
| ------------- | ------------- |
| `basis` | List of n-vectors of class `sympy.Matrix` which correspond to the consecutive ordered basis elements.  |
| `basisElements`  | List of symbols of class `sympy.Symbol` which are used to represent elements of algebra in the form of expressions rather than vectors of coefficients.  |
| `struct_const` | List of n-vector of class `sympy.Matrix` storing the information of structural constants of the Lie algebra. |
| `parent` | If the object is a subalgebra of other Lie algebra, this field indicates the parent object. Otherwise this field is set to be `self`. |

### Methods
Assume that basis has length n and m is length of `basisElements` attribute. The LieAlgebra class has the following methods:
| Method | Meaning |
| -------- | --------- |
| isZero() | Return `True` if basis has dimension 0, `False` otherwise. |
| ad(x) | Return matrix of the adjoint representation of `x` - a list of `m` numbers representing the linear combination of the basis elements. |
| multiply(x,y) | Return result of Lie bracket of [x,y] where both x and y are m-vectors of coefficients of the expresssion. The result is an m-vector as well. |
| subalgebra(X) | Return a LieAlgebra object which will be a Lie subalgebra of `self` where `X` is a list of m-vectors which will serve as a basis of the subalgebra. |
| ProductIdeal(g,h) | Return a LieAlgebra object - a product ideal for ideals g and h in `self`. |
| LowerCentralSeries() | Return a list of LieAlgebra objects - lower central series of `self`. |
| DerivedSeries() | Return a list of LieAlgebra objects - derived series of `self`. |
| isAbelian() | Return `True` if the algebra is abelian, `False` otherwise. |
| isSolvable() | Return `True` if the algebra is solvable, `False` otherwise. |
| isNilpotent() |  Return `True` if the algebra is nilpotent, `False` otherwise. |
| isSemisimple() | Return `True` if the algebra is semisimple, `False` otherwise. |
| SolvableRadical() | Return solvable radical of `self` as a LieAlgebra object.|
| NilRadical() | Return nilradical of `self` as a LieAlgebra object. |
| LeviDecomposition() | Perform Levi decomposition of `self` and return 2-tuple of LieAlgebras - its solvable radical and Levi (semisimple) subalgebra. |

**Examples**

Continuing from the LieAlgebra `L` object from previous example:
```python
>>> L.NilRadical()
Lie algebra <x_1, x_2, x_3, x_4, >
>>> L.DerivedSeries()
[Lie algebra <x_1, x_2, x_3, x_4, x_5, >, Lie algebra <x_1, x_2,
 x_3, x_4, >, Lie algebra <x_1, x_2, >, Lie algebra <>]
>>> L.ad([0,1,3,4,0])
Matrix([[0,-4,0,1,0], [0,0,-4,3,0], [0,0,0,0,3], [0,0,0,0,-4],
[0,0,0,0,0]])
>>> L.multiply([0,0,0,0,1],[0,0,0,1,0])
Matrix([[0],[0],[0],[1],[0]])
>>> K = L.subalgebra([[1,0,0,0,0],[0,1,0,0,0],[0,0,1,0,0]])
>>> K.isAbelian()
True
```

## UEA class
One can create an universal enveloping algebra out of the given LieAlgebra object. The UEA class has the following methods:

| Method | Meaning |
| -------- | --------- |
| OrderedForm(x) | Argument `x` is an object of class `sympy.expr`, a linear combination of noncommutative monomials consisting of symbols belonging to `L.basisElements`. The method returns an equivalent expression in the canonical ordered form. |
| basisElements(d) | Returns a set of canonically ordered elements of basis of the UEA of given degree `d`. |

**Examples**

```python
>>> UL = UEA(L)
>>> UL.OrderedForm(x[5]*x[4]*x[4])
2*x_4**2 + x_4**2*x_5
>>> UL.basisElements(2)
{x_2*x_3, x_5**2, x_1*x_3, x_3**2, x_4*x_5, x_1*x_4, x_1*x_5,
x_2*x_4, x_2**2, x_3*x_5, x_4**2, x_3*x_4, x_1**2,
 x_2*x_5, x_1*x_2}
```