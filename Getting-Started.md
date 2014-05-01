## Introduction

QuantPDE is a high-performance, open-source, C++ library for pricing derivatives.

## Linking (or a lack thereof)

To take advantage of as much compile-time auto-vectorization as possible, the Core QuantPDE routines are not compiled (and hence there is nothing to link to when you are writing code that uses the Core QuantPDE routines). Simply start with:

```cpp
#include <QuantPDE/Core>

using namespace QuantPDE; // Everything lives in the QuantPDE namespace
```

Pricing routines for particular derivatives, on the other hand, are compiled.

## Unrolled vectors

When solving a high-dimensional problem (i.e. > 1), it is necessary to unroll the numerical solution into a single vector in order to be able to pass it to a linear solver. For example, consider the following code:

```cpp
// Create a 2-dimensional grid
Grid2d G(X, Y); // X and Y are of type Axis

Vector v = G.vector(); // Returns a vector of size 3 * 5 = 15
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

for(Index i = 0; i < X.size(); i++) {
    for(Index j = 0; j < Y.size(); j++) {
        // v_{i, j} = X_i * Y_j
        v_G(i, j) = X(i) * Y(j);
    }
}
```

Alternatively, one can also use accessors as iterable objects to accomplish the same goal:

```cpp
for( auto v_ij : G.accessor(v) ) {
        // Get the indices i and j associated with this node
        auto ij = &v_ij;
        Index i = ij[0], j = ij[1];
        // Set the value at this node
        *v_ij = X(i) * Y(j);
}
```

In particular, the dereference operator & returns ```cpp const Index *index```.

The latter method is more useful when the dimension (i.e. number of axes) of the grid is not known ahead of time.
