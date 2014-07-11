# Introduction

QuantPDE is a high-performance, open-source, C++(>=11) library for pricing derivatives.

> **Warning:** QuantPDE has only currently been verified to work with **Clang >= 3.4** and **gcc >= 4.7**. The first milestone release will be verifiably more cross-compiler (in particular, MSVC will be supported). Technically, any compiler that has standards-compliant C++>=11 support should be able to compile QuantPDE.

# Examples

Several option-pricing examples can be found in the ```test``` directory bundled with QuantPDE:

1. [Vanilla Bermudan put](https://github.com/parsiad/QuantPDE/blob/master/test/bermudan_put.cpp)
2. [European call with jumps](https://github.com/parsiad/QuantPDE/blob/master/test/jump_diffusion.cpp)
3. [Unequal borrowing/lending rates in a European straddle option](https://github.com/parsiad/QuantPDE/blob/master/test/unequal_borrowing_lending_rates.cpp)
4. [A convergence table for European/American puts/calls](https://github.com/parsiad/QuantPDE/blob/master/test/vanilla_convergence_table.cpp)

> **Technical note:** The jump-diffusion in the library used in example (2) uses an explicit evaluation of the correlation integral appearing in the partial integro-differential equation (PIDE) uses the method described in  _d'Halluin, Yann, Peter A. Forsyth, and Kenneth R. Vetzal. "Robust numerical methods for contingent claims under jump diffusion processes." IMA Journal of Numerical Analysis 25.1 (2005): 87-112_.

> **Technical note:** The American option valuation technique used in example (4) uses the penalty method described in _d’Halluin, Yann, Peter A. Forsyth, and George Labahn. "A penalty method for American options with jump diffusion processes." Numerische Mathematik 97.2 (2004): 321-352_.

## Tutorial: Pricing a Bermudan put with a local volatility function

> **Notes:** If you are looking to launch your first application using QuantPDE as quickly as possible, try reading this tutorial once omitting any text seen in this typeface, while simultaneously implementing the application using the code provided. Come back and read these blurbs when you feel ready! 

A Bermudan option is one that gives its holder **the right to exercise a finite number of times** (the name is a pun: Bermuda, a British overseas territory, is somewhat American and somewhat European). In this tutorial, we show you how to price a Bermudan put with a **local volatility function**.

> **Technical note:** Local volatility is a technical term meaning that the volatility of the assets is a function of their value and time. The vanilla Black-Scholes model assumes constant volatility (see https://en.wikipedia.org/wiki/Black%E2%80%93Scholes_equation#Derivation).

### Including QuantPDE

The first thing we do is include QuantPDE and the associated modules that we are going to use. We also include a few other things from the standard library (namespace ```std```) to be used in the tutorial.

```cpp
#include <QuantPDE/Core>
#include <QuantPDE/Modules/Operators>

using namespace QuantPDE;
using namespace QuantPDE::Modules;

#include <algorithm> // std::max
#include <iostream>  // std::cout, std::endl

using namespace std;
```

To take advantage of as much compile-time auto-vectorization as possible, the Core QuantPDE routines are not compiled (and hence there is nothing to link to when you are writing code that uses the Core QuantPDE routines).

> **Technical note:** In the future, QuantPDE will be bundled with particular pricing routines for particular common and exotic options. These will need to be linked.

### Creating a spatial grid

Next, we create a spatial grid upon which the PDE is solved. Future versions of QuantPDE will include provisions to automatically generate grids (e.g. based on contract features such as the strike price, etc.). For now, we use a grid that is hand-picked to place many nodes near the strike price ```K = 100```.

```cpp
RectilinearGrid1 grid(
	Axis {
		0., 10., 20., 30., 40., 50., 60., 70.,
		75., 80.,
		84., 88., 92.,
		94., 96., 98., 100., 102., 104., 106., 108., 110.,
		114., 118.,
		123.,
		130., 140., 150.,
		175.,
		225.,
		300.,
		750.,
		2000.,
		10000.
	}
);
```

> **Templates and the curse of dimensionality:** If a typename in QuantPDE has an integer as a suffix (e.g. ```RectilinearGrid1```), that integer refers to the type's dimensionality. As a general rule of thumb, everything in the Core library is templated such that problems of arbitrary dimension can be solved. ```RectilinearGrid1``` is a ```typedef``` for ```RectilinearGrid<1>```.

> In the Core library, templates with dimension parameters come with easy-to-use ```typedef```s for dimensions one to three. For example, ```RectilinearGrid2``` and ```RectilinearGrid3``` are also available types.

> PDEs of dimension greater than 3 are often prohibitively expensive to solve. This exponential increase in complexity per added dimension is sometimes referred to as _the curse of dimensionality_. Regardless, writing code for high-dimensional problems is identical to writing code for low-dimensional problems.

> **Technical note:** In this tutorial, we use constant timestepping on the above rectilinear grid to solve for the option price. For those of you unfamiliar with numerical PDE methods, adding more nodes to the grid and decreasing the size of the timestep will increase the accuracy of the solution.

> For example, the grid can be refined in-place by adding a new node between each adjacent nodes. This particular grid-refinement procedure can be performed by calling ```grid.refine( RectilinearGrid1::NewTickBetweenEachPair() );``` as many times as required.

### Payoffs (a first taste of QuantPDE's use of lambda expressions)

Next, we create the payoff function for a put. QuantPDE makes heavy use of lambda expressions (introduced in C++11) for rapid development.

```cpp
// Strike price
const Real K = 100.;

// Payoff for a put option
auto payoff = [K] (Real S) {
	return max( K - S, 0 );
};
```

> **Technical note**: A lambda expression (a.k.a. lambda function, anonymous function) is a function definition that is not bound to an identifier (see https://en.wikipedia.org/wiki/Lambda_(programming)#C.2B.2B_.28since_C.2B.2B11.29).

### Exercise events (a more refined taste)

Now, for the fun part. We assume that the holder of the Bermudan option is given the right to exercise the option a finite number of (uniformly spaced) times.

> **Derivation of exercise constraints:** Let ```te``` be an exercise time. At ```te```, the holder has the right to either exercise their contract or to continue holding it. Letting ```V-``` be the value of the option immediately before ```te``` (technically, as ```t->te-```) and ```V``` be the value of the option immediately after the exercise time (technically, as ```t->te+```). The price immediately before ```te``` should be the maximum of the continuation and exercise values: ```V-(S) = max( V(S), K - S, 0 ) = max( V(S), K - S )```. The last equality follows since ```V(S)``` is nonnegative (this fact takes more than one or two lines to prove, but the intuition is simple: the option price for a put can never be negative).

```cpp
// Initial time
const Real t0 = 0.;

// Expiry time
const Real T = 1.;

// Timestep size
const Real dt = 0.01;

// Number of exercise times
const int E = 10;

// Relates the value of V- to V (see the above derivation)
auto event = [K] (const Interpolant1 &V, Real S) {
	return max( V(S) , K - S );
};

ReverseConstantStepper stepper(t0, T, dt);

// Create uniformly spaced exercise times
for(int e = 0; e < E; e++) {
	// Time at which the event takes place
	const te = T / E * e;

	// Add the event
	stepper.add(te, event, grid);
}
```

### The Black-Scholes operator

> **Technical note:** Between exercise times, we solve the underlying PDE using a backward differentiation formula of order two (see https://en.wikipedia.org/wiki/Backward_differentiation_formula) that begins by solving from the expiry time to the initial time (recall that option pricing is often formulated as a dynamic programming problem; see https://en.wikipedia.org/wiki/Dynamic_programming and https://en.wikipedia.org/wiki/Hamilton%E2%80%93Jacobi%E2%80%93Bellman_equation). We use ```QuantPDE::Modules::BlackScholes``` to capture the "evolution" of the option price.

The particular local volatility function we use is of the form ```alpha / S```, where ```S``` is the stock price. The interest rate is constant. In other words, under the risk-neutral measure, ```dS = r S dt + alpha dZ``` (```Z``` denotes a Wiener process, and the equation should be interpreted in the usual Ito integral equation sense; see https://en.wikipedia.org/wiki/Stochastic_differential#Use_in_probability_and_mathematical_finance).

```cpp
// Interest rate
const Real r = 0.04;

// Local volatility function
const Real alpha = 20.;
auto v = [alpha] (Real S) {
	return alpha / S;
};

// A function of time and space could have been specified by using
// [] (Real t, Real S) { ... }

// Dividends
const Real q = 0.;

// Black-Scholes operator
BlackScholes bs(grid, r, v, q);

// Backward-differentiation formula of order two
ReverseLinearBDFTwo bdf2(grid, bs);
bdf2.setIteration(stepper);
```

> **QuantPDE optimizes your problem under-the-hood to squeeze as much speed out of your machine as possible!** In this example, QuantPDE is able to recognize that the interest rate and dividend rate are constant, while the volatility function is local, but does not depend on time. Since all of the coefficients being passed to the Black-Scholes operator are not functions of time, _QuantPDE solves the linear systems occurring at every timestep using a single factorization of a matrix!_ This results in large speed boosts.

### Running the solver

Everything is good to go! All that remains to be done is to run the solver!

> **Technical note:** QuantPDE is not currently bundled with a tridiagonal solver (but will be in a future iteration). So, even though the resulting linear system is tridiagonal, the tutorial uses the biconjugate gradient stabilized method solver (see https://en.wikipedia.org/wiki/Biconjugate_gradient_stabilized_method).

```cpp
// Linear system solver
BiCGSTABSolver solver;

// Get the solution
auto V = stepper.solve(
	grid,   // Domain
	payoff, // Initial condition
	bdf2,   // Backward-differentiation formula
	solver  // Linear system solver
);
```

Note that the solution is returned as a function-like object. We can query the value of the option for any initial stock price by:

```cpp
// Initial stock price
const Real S0 = 100.;

// The value of a Bermudan-put for an initial stock price of 100
cout << V(S0) << endl;
```

We can even print a range of values!

```cpp
RectilinearGrid1 printGrid( Axis::range(0., 10., 200.) );
cout << accessor( printGrid, V );
```

**Great work!** You've successfully written your first program in QuantPDE.

## The power of lambda expressions

The above tutorial uses lambda expressions to describe the evolution of the option using simple mathematical notation:

* Specifying the payoff: ```max( K - S, 0. )```
* Specifying a local volatility function: ```alpha / S```
* Specifying the exercise constraints: ```max( V(S), K - S )```

If you are not convinced yet of the added convenience gained from using lambdas, consider modifying the above code so that in addition to the exercise constraints, the underlying stock pays out **discrete dividends** of one dollar at each event time.

> **Derivation of the dividend condition:** The price of a stock after a dividend date is ```(S+) = max( (S-) - D, 0 )```, where ```S+``` is the stock price immediately after the dividend payment and ```S-``` is the stock price immediately before the dividend payment.

We can easily accomplish this by:

```cpp

// A discrete dividend of one dollar
const D = 1.;

// Relates the value of V- to V (see the above derivation)
auto dividendEvent = [D] (const Interpolant1 &V, Real S) {
	return V( max(S - D, 0.) );
};

// Create uniformly spaced dividend payouts
for(int e = 0; e < E; e++) {
	// Time at which the event takes place
	const te = T / E * e;

	// Add the event
	stepper.add(te, dividendEvent, grid);
}
```

> **Technical note:** Note that the order of events at each exercise time is important! A contract whose underlying dividends are paid out before a holder's right to exercise is not the same as a contract whose underlying dividends are paid out after a holder's right to exercise. If we are modelling the former, the above code should be placed before the for-loop responsible for adding exercise events.

***

# Matrices and vectors

```cpp
#include <QuantPDE/Core>

using namespace QuantPDE; // Everything lives in the QuantPDE namespace
```

> **Technical note:** In the future, QuantPDE will be bundled with particular pricing routines for particular common and exotic options. These will need to be linked.

## Grids

A Grid is a convenience class representing a rectilinear grid.

```cpp
Axis X { 0., 1., 2., 3., 4., 5. };
Axis Y { 0., 25., 50., 75., 100. };

// Create a rectilinear grid consisting of 6 * 5 = 30 nodes
RectilinearGrid2 G(X, Y);
```

Grids can be of arbitrary dimension via the use of the ```GridXd``` type. For low dimensional grids, the corresponding low-dimensional type (e.g. ```Grid1d```, ```Grid2d```, etc.) should always be used in lieu of ```GridXd```, as the latter provides more flexibility at the cost of performance.

## Unrolling

### Vectors

When solving a high-dimensional problem (i.e. > 1), it is necessary to unroll the numerical solution into a single vector in order to be able to pass it to a linear solver. For example, consider the following code:

```cpp
// Create a 2-dimensional grid
RectilinearGrid2 G(X, Y); // X and Y are of type Axis

Vector v = G.vector();
for(Index i = 0; i < X.size(); i++) {
    for(Index j = 0; j < Y.size(); j++) {
        // v_{i, j} = X_i * Y_j
        v(i + j * X.size()) = X(i) * Y(j);
    }
}
```

As this is tedious work (especially in higher-dimensions), QuantPDE provides a mechanism to make indexing into an unrolled vector natural. 

```cpp
// Create an accessor to the vector
auto v_G = G.accessor(v);

for(auto v_xy : G.accessor(v)) {
    // Get the coordinates associated with this node
    auto xy = &v_xy; // xy is of type std::array<Real, 2>
    Real x = xy[0], y = xy[1];

    // Set the value at this node
    v_xy = x * y;
}
```

The address-of operator ```&``` is used to retrieve the indices associated with the relevant node (the operator has a return type of ```const Index *index```). The dereference operator ```*```  retrieves a reference to the value in the vector associated with the relevant node (the operator has a return type of ```double &``` or ```double```, depending on the context).

The latter method is more useful when the dimension (i.e. number of axes) of the grid is not known ahead of time.

### Matrices (square)

Similarly, QuantPDE provides an easy way to index into matrices when the underlying problem is high-dimensional. Currently, QuantPDE only supports row major orderings. The example below builds the discrete Laplace operator.

```cpp
// Create a 2-dimensional grid
RectilinearGrid2 G(X, Y);
Index m = X.size();
Index n = Y.size();

// Create a matrix with 4 nonzero elements reserved per row
auto M_G = G.builder( IntegerVector::Constant(G.size(), 4) );

// Branching inside the loop is expensive and should be eliminated
// in production code
for(Index i = 0; i < m; i++) {
        for(Index j = 0; j < n; j++) {
                if(i > 0)     M_G(i, j, i - 1, j    ) = -1.;
                if(j > 0)     M_G(i, j, i,     j - 1) = -1.;
                              M_G(i, j, i,     j    ) =  4.;
                if(j < n - 1) M_G(i, j, i,     j + 1) = -1.;
                if(i < m - 1) M_G(i, j, i + 1, j    ) = -1.;
        }
}

// The following results in undefined behaviour since we have already
// assigned a value to this position:
// M_G(0, 0, 0, 0) = 4.;

// This should only be called once; calling this twice results in
// undefined behaviour
Matrix M = M_G.matrix();
```