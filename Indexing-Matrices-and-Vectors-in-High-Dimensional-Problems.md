It is sometimes the case that you may need to write numerical code that goes beyond what is included in the Core routines and provided Modules (e.g. discretizing new operators, creating new solution methods, etc.). In this code, you will undoubtedly have to manipulate matrices and vectors. QuantPDE provides some simple indexing provisions for matrices and vectors in higher-dimensional domains.

# Rectilinear grids

A RectilinearGrid is the simplest type of domain available in QuantPDE:

```cpp
Axis X { 0., 1., 2., 3., 4., 5. };
Axis Y { 0., 25., 50., 75., 100. };

// Create a rectilinear grid consisting of 6 * 5 = 30 nodes
RectilinearGrid2 G(X, Y);
```

# Unrolling

## Vectors

When solving a high-dimensional problem (i.e. > 1), it is necessary to unroll the numerical solution into a single vector in order to be able to pass it to a linear solver. For example, consider the following code:

```cpp
// Create a 2-dimensional grid
RectilinearGrid2 G(X, Y); // X and Y are of type Axis

// Create a vector
Vector v = G.vector();

// Fill its components
for(Index i = 0; i < X.size(); i++) {
    for(Index j = 0; j < Y.size(); j++) {
        // v_{i, j} = X_i * Y_j
        v(i + j * X.size()) = X(i) * Y(j);
    }
}
```

As this is tedious work (specifically in higher-dimensions, and when the loop structure isn't so simple), QuantPDE provides a mechanism to make indexing into an unrolled vector natural. 

```cpp
// Create a 2-dimensional grid
RectilinearGrid2 G(X, Y); // X and Y are of type Axis

// Create a vector
Vector v = G.vector();

// Create an accessor to the vector v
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

### It's easier with lambdas

With lambda expressions, we can also accomplish the above in a few lines of code:

```cpp
// Create a 2-dimensional grid
RectilinearGrid2 G(X, Y); // X and Y are of type Axis

// Take the image of f(x,y) = xy on G
auto f = [] (Real x, Real y) { return x * y; };
Vector v = G.image(f);
```

This is generalized further by the class Map, which describes a mapping from a function to a vector whose components correspond to the nodes of say, a ```RectilinearGrid<N>``` (more generally, a ```Domain```).

The template ```PointwiseMap<N>``` is a wrapper for the ```image``` function.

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