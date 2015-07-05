# Introduction

QuantPDE is a high-performance, open-source, C++(>=11) library for pricing derivatives.

> **Warning:** QuantPDE has only currently been verified to work with **Clang >= 3.4** and **gcc >= 4.7**. The first milestone release will be verifiably more cross-compiler (in particular, MSVC will be supported). Technically, any compiler that has standards-compliant C++>=11 support should be able to compile QuantPDE.

Installation is dead simple. See [this page on the Wiki](https://github.com/parsiad/QuantPDE/wiki/Installation).

# Examples

In addition to the **tutorial below**, several option-pricing examples can be found in the ```examples``` directory bundled with QuantPDE (listed in order of difficulty):

1. [Black Scholes put](https://github.com/parsiad/QuantPDE/blob/master/examples/black_scholes.cpp)
2. [Vanilla Bermudan put](https://github.com/parsiad/QuantPDE/blob/master/examples/bermudan_put.cpp)
3. [European call with jumps](https://github.com/parsiad/QuantPDE/blob/master/examples/jump_diffusion.cpp)
4. [Unequal borrowing/lending rates in a European straddle option](https://github.com/parsiad/QuantPDE/blob/master/examples/unequal_borrowing_lending_rates.cpp)
5. [A convergence table for European/American (digital or nondigital) puts/calls](https://github.com/parsiad/QuantPDE/blob/master/examples/convergence_table.cpp)

> **Technical note:** The jump-diffusion in the library used in example (3) uses an explicit evaluation of the correlation integral appearing in the partial integro-differential equation (PIDE) via the method described in  _d'Halluin, Yann, Peter A. Forsyth, and Kenneth R. Vetzal. "Robust numerical methods for contingent claims under jump diffusion processes." IMA Journal of Numerical Analysis 25.1 (2005): 87-112_.

> **Technical note:** The American option valuation technique used in example (4) uses the penalty method described in _d’Halluin, Yann, Peter A. Forsyth, and George Labahn. "A penalty method for American options with jump diffusion processes." Numerische Mathematik 97.2 (2004): 321-352_.

## Tutorial: Pricing a Bermudan put with a local volatility function

> **Notes:** If you are looking to launch your first application using QuantPDE as quickly as possible, try reading this tutorial once omitting any text seen in this typeface, while simultaneously implementing the application using the code provided. Come back and read these blurbs when you feel ready! 

A Bermudan option is one that gives its holder **the right to exercise a finite number of times** (the name is a pun: Bermuda, a British overseas territory, is somewhat American and somewhat European). In this tutorial, we show you how to price a Bermudan put with a **local volatility function**. The code for this tutorial is available at https://github.com/parsiad/QuantPDE/blob/master/examples/tutorial.cpp.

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

To take advantage of as much compile-time auto-vectorization as possible, the Core and Modules routines are not compiled into objects (and hence there is nothing to link to!).

> **Technical note:** In the future, QuantPDE will be bundled with black-box pricing routines for particular contracts. These routines will be compiled into a library for convenience, and linking will be necessary to use them.

### Creating a spatial grid

Next, we create a spatial grid upon which the PDE is solved. We create a grid that places many nodes around the strike price ```K = 100```.

```cpp
// Strike price
const Real K = 100.;

// Hand-picked grid (this is generally not a robust approach)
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

Because the stock is never negative, we specify ```0``` as a left-hand boundary. Although the options pricing problem is specified for any S arbitrarily large, we have to truncate our grid at some finite point. We pick ```10000```. We want high accuracy results around ```K = 100```, and hence cluster nodes around this point. The higher the specified intensity, the more nodes will be placed near ```K```.

> **Alternatively**, we can generate a grid to automatically place many nodes near the strike price ```K = 100```:
>
> ```cpp
// Automatic grid
RectilinearGrid1 grid(
    Axis::cluster(
        0.,   // Left-hand boundary
        K,    // Feature to cluster nodes around
        200., // Right-hand boundary
        64,   // Number of nodes
        5.    // Intensity with which to cluster around K
    )
    + Axis { 225., 300., 750., 2000., 10000. }
);
```
>
> The higher the intensity, the more nodes will be placed around ```K```. The ```+``` operator creates a new axis by taking the union of points in existing axes. We hand-picked the points far away from the strike since only a few are needed in that region for high accuracy.

> **Templates and the curse of dimensionality:** If a typename in QuantPDE has an integer as a suffix (e.g. ```RectilinearGrid1```), that integer refers to the type's dimensionality. As a general rule of thumb, everything in the Core library is templated such that problems of arbitrary dimension can be solved. ```RectilinearGrid1``` is a ```typedef``` for ```RectilinearGrid<1>```.

> In the Core library, templates with dimension parameters come with easy-to-use ```typedef```s for dimensions one to three. For example, ```RectilinearGrid2``` and ```RectilinearGrid3``` are also available types.

> PDEs of dimension greater than 3 are often prohibitively expensive to solve. This exponential increase in complexity per added dimension is sometimes referred to as _the curse of dimensionality_. Regardless, writing code for high-dimensional problems is identical to writing code for low-dimensional problems.

> **Technical note:** In this tutorial, we use constant timestepping on the above rectilinear grid to solve for the option price. For those of you unfamiliar with numerical PDE methods, adding more nodes to the grid and decreasing the size of the timestep will increase the accuracy of the solution (generally speaking).

> For example, the grid can be refined by adding a new node between each adjacent nodes. This particular grid-refinement procedure can be performed by the line ```auto newGrid = grid.refined();```. If you would like to repeat this procedure multiple times, you can pass a positive integer ```n``` to the ```refined()``` function as its first and only argument. The larger the integer ```n```, the finer the resulting grid. A value of zero results in no refinement.

### Payoffs (a first taste of QuantPDE's use of lambda expressions)

Next, we create the payoff function for a put. QuantPDE makes heavy use of lambda expressions (introduced in C++11) for rapid development.

```cpp
// Payoff for a put option
auto payoff = [K] (Real S) {
	return max( K - S, 0. );
};
```

> **Technical note**: A lambda expression (a.k.a. lambda function, anonymous function) is a function definition that is not bound to an identifier (see https://en.wikipedia.org/wiki/Lambda_(programming)#C.2B.2B_.28since_C.2B.2B11.29).

### Exercise events (a more refined taste)

Now, for the fun part. We assume that the holder of the Bermudan option is given the right to exercise the option a finite number of (uniformly spaced) times.

> **Derivation of exercise constraints:** Let ```te``` be an exercise time. At ```te```, the holder has the right to either exercise their contract or to continue holding it. Letting ```V-``` be the value of the option immediately before ```te``` (technically, as ```t->te-```) and ```V``` be the value of the option immediately after the exercise time (technically, as ```t->te+```). The price immediately before ```te``` should be the maximum of the continuation and exercise values: ```V-(S) = max( V(S), max( K - S, 0 ) ) = max( V(S), K - S )```. The last equality follows since ```V(S)``` is nonnegative (we omit the proof of this fact, but the intuition is simple: the option price for a put can never be negative).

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
auto exerciseEvent = [K] (const Interpolant1 &V, Real S) {
	return max( V(S), K - S );
};

ReverseConstantStepper stepper(t0, T, dt);

// Create uniformly spaced exercise times
for(int e = 0; e < E; ++e) {
	// Time at which the event takes place
	const Real te = T / E * e;

	// Add the event
	stepper.add(te, exerciseEvent, grid);
}
```

### The Black-Scholes operator

> **Technical note:** Between exercise times, we solve the underlying PDE using a backward differentiation formula of order two (see https://en.wikipedia.org/wiki/Backward_differentiation_formula) that begins by solving from the expiry time to the initial time (recall that option pricing is often formulated as a dynamic programming problem; see https://en.wikipedia.org/wiki/Dynamic_programming). We use ```QuantPDE::Modules::BlackScholes``` to capture the "evolution" of the option price.

The particular local volatility function we use is of the form ```alpha / S```, where ```S``` is the stock price. The interest rate is constant. In other words, under the risk-neutral measure, ```dS / S = r dt + alpha dZ``` (```Z``` denotes a Wiener process, and the equation should be interpreted in the usual Ito sense; see https://en.wikipedia.org/wiki/Stochastic_differential#Use_in_probability_and_mathematical_finance).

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
BlackScholes1 bs(grid, r, v, q);

// Backward-differentiation formula of order two
ReverseBDFTwo bdf2(grid, bs);
bdf2.setIteration(stepper);
```

> **QuantPDE optimizes your problem under-the-hood to squeeze as much speed out of your machine as possible!** In this example, QuantPDE is able to recognize that the interest rate and dividend rate are constant, while the volatility function is local, but does not depend on time. Since all of the coefficients being passed to the Black-Scholes operator are not functions of time, _QuantPDE solves the linear systems occurring at every timestep using a single factorization of a matrix!_ This results in large speed boosts.

### Running the solver

Everything is good to go! All that remains to be done is to run the solver!

> **Technical note:** QuantPDE is not currently bundled with a tridiagonal solver (but may be in a future iteration). So, even though the resulting linear system is tridiagonal, the tutorial uses the biconjugate gradient stabilized method solver (see https://en.wikipedia.org/wiki/Biconjugate_gradient_stabilized_method).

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
// Axis::range(a, b, c) creates ticks a to c using a step-size of b
// This is equivalent to the a:b:c notation used in MATLAB/Octave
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

> **Derivation of the dividend condition:** The price of a stock immediately after a dividend date is ```S = max( (S-) - D, 0 )```, where ```S-``` is the stock price immediately before the dividend payment. Letting ```V-``` and ```V``` be the prices of the contract immediately before and after the dividend is paid out. Then, ```V-(S-) = V(S) = V( max( (S-) - D, 0 ) )```.

We can easily accomplish this by:

```cpp

// A discrete dividend of one dollar
const Real D = 1.;

// Relates the value of V- to V (see the above derivation)
auto dividendEvent = [D] (const Interpolant1 &V, Real S) {
	return V( max( S - D, 0. ) );
};

// Create uniformly spaced dividend payouts
for(int e = 0; e < E; ++e) {
	// Time at which the event takes place
	const Real te = T / E * e;

	// Add the event
	stepper.add(te, dividendEvent, grid);
}
```

> **Technical note:** Note that the order of events at each exercise time is important! A contract whose underlying dividends are paid out before a holder's right to exercise is not the same as a contract whose underlying dividends are paid out after a holder's right to exercise. If we are modelling the former, the above code should be placed before the for-loop responsible for adding exercise events.