This document outlines coding conventions used in the QuantPDE library.

# ```noexcept``` qualifier

The ```noexcept``` qualifier should be used on all constructors and assignment operators when possible. ```noexcept``` is omitted on destructors as they are implicitly qualified with ```noexcept```. 