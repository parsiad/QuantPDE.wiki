# Introduction

QuantPDE is a high-performance, open-source, C++(>=11) library for pricing derivatives.

**Warning: QuantPDE is still in its infancy! As such, this Wiki is currently incomplete, and function/variable names are subject to change. However, if you happen to be an interested developer/practitioner, we encourage you to tinker :-)**

# Tutorial: Pricing a Bermudan put with a local volatility function

A Bermudan option is one that gives its holder **the right to exercise a finite number of times** (the name is a pun: Bermuda, a British overseas territory, is somewhat American and somewhat European). In this tutorial, we show you how to price a Bermudan put with a **local volatility function**.

The first thing we do is include QuantPDE and the associated modules that we are going to use. We also include a few other things we use in the tutorial.

```cpp
#include <QuantPDE/Core>
#include <QuantPDE/Modules/Operators>

using namespace QuantPDE;
using namespace QuantPDE::Modules;

#include <algorithm> // std::max
#include <iostream>  // std::cout, std::endl

using namespace std;
```

Next, we create a spatial grid upon which the PDE is solved. Future versions of QuantPDE will include provisions to automatically generate grids (e.g. based on contract features such as the strike price, etc.).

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

Next, we create the payoff function for a put. QuantPDE makes heavy use of lambda functions (introduced in C++11) for rapid development.

```cpp
// Strike price
const Real K = 100.;

// Payoff for a put option
auto payoff = [K] (Real S) { return max(K - S, 0); };
```

Now, for the fun part. We assume that the holder of the Bermudan option is given the right to exercise the option a finite number of (uniformly spaced) times.

```cpp
// Initial time
const Real t0 = 0.;

// Expiry time
const Real T = 1.;

// Timestep size
const Real dt = 0.01;

// Number of exercise times
const int E = 10;

// Create ten uniformly spaced exercise times
ReverseConstantStepper stepper(t0, T, dt);
for(int e = 0; e < E; e++) {
	stepper.add(
		// Time at which the event takes place
		T / E * e,
		
		// Take the maximum of the continuation and exercise values
		[K] (const Interpolant1 &V, Real S) {
			return max( V(S) , K - S );
		},

		// Grid to use for interpolation
		grid
	);
}
```

Between exercise times, we solve the underlying PDE using a backward differentiation formula of order 2 (see https://en.wikipedia.org/wiki/Backward_differentiation_formula) that begins by solving from the expiry time to the initial time (recall that option pricing is often formulated as a dynamic programming problem; see https://en.wikipedia.org/wiki/Dynamic_programming and https://en.wikipedia.org/wiki/Hamilton%E2%80%93Jacobi%E2%80%93Bellman_equation). We use ```QuantPDE::Modules::BlackScholes``` to capture the "evolution" of the option price.

The particular local volatility function we use is of the form ```alpha / S```. The interest rate is constant. In other words, under the risk-neutral measure, ```dS = rS dt + alpha dZ``` (```Z``` denotes a Wiener process, and the equation should be interpreted in the usual Ito integral equation sense; see https://en.wikipedia.org/wiki/Stochastic_differential#Use_in_probability_and_mathematical_finance).

```cpp
// Interest rate
const Real r = 0.04;

// Local volatility function
const Real alpha = 20.;
auto v = [alpha] (Real S) { return alpha / S; };
// A function of time can also be used by using the prototype [] (Real t, Real S) { ... }

// Dividends
const Real q = 0.;

// Black-Scholes operator
BlackScholes bs(grid, r, v, q);

// Backward-differentiation formula of order 2
ReverseLinearBDFTwo bdf2(grid, bs);
bdf2.setIteration(stepper);
```

QuantPDE is able to recognize that the interest rate and dividend rate are constant, while the volatility function is local, but does not depend on time. Since all of the coefficients being passed to the Black-Scholes operator are not functions of time, **QuantPDE is smart enough to recognize that it only needs to factor the matrix appearing in the linear system (solved at every timestep) once, and solve each system using this saved factorization!** This results in large speed boosts.

Everything is good to go! All that remains to be done is to run the solver!

**Technical note:** QuantPDE is not currently bundled with a tridiagonal solver (but will be in a future iteration). So, even though the resulting linear system is tridiagonal, the tutorial uses the biconjugate gradient stabilized method solver (see https://en.wikipedia.org/wiki/Biconjugate_gradient_stabilized_method).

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

## Tutorial 2: American options with jumps

We evaluate the price of an American put option following a jump-diffusion process. The equations we are looking to solve are the usual variational inequalities:

# Linking (or a lack thereof)

To take advantage of as much compile-time auto-vectorization as possible, the Core QuantPDE routines are not compiled (and hence there is nothing to link to when you are writing code that uses the Core QuantPDE routines). Simply start with:

```cpp
#include <QuantPDE/Core>

using namespace QuantPDE; // Everything lives in the QuantPDE namespace
```

Pricing routines for particular derivatives, on the other hand, are compiled.

# Grids

A Grid is a convenience class representing a rectilinear grid.

```cpp
Axis X { 0., 1., 2., 3., 4., 5. };
Axis Y { 0., 25., 50., 75., 100. };

// Create a rectilinear grid consisting of 6 * 5 = 30 nodes
RectilinearGrid2 G(X, Y);
```

Grids can be of arbitrary dimension via the use of the ```GridXd``` type. For low dimensional grids, the corresponding low-dimensional type (e.g. ```Grid1d```, ```Grid2d```, etc.) should always be used in lieu of ```GridXd```, as the latter provides more flexibility at the cost of performance.

# Unrolling

## Vectors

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

## Matrices (square)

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