# Introduction

This document outlines coding conventions used in the QuantPDE library. QuantPDE assumes C++11. As such, C++14 should be avoided if possible (especially in Core routines).

# The rule of three, four, and five

## Explicitly Defaulted and Deleted Functions

**"Explicitly Defaulted and Deleted Functions." Microsoft Developer Network. Microsoft. 11 May 2014 <http://msdn.microsoft.com/en-us/library/dn457344.aspx>.**

* If any constructor is explicitly declared, then no default constructor is automatically generated.
* If a virtual destructor is explicitly declared, then no default destructor is automatically generated.
* If a move constructor or move-assignment operator is explicitly declared, then:
    * No copy constructor is automatically generated.
    * No copy-assignment operator is automatically generated.
* If a copy constructor, copy-assignment operator, move constructor, move-assignment operator, or destructor is explicitly declared, then:
    * No move constructor is automatically generated.
    * No move-assignment operator is automatically generated.
* If a copy constructor or destructor is explicitly declared, then automatic generation of the copy-assignment operator is deprecated.
* If a copy-assignment operator or destructor is explicitly declared, then automatic generation of the copy constructor is deprecated.

### Rule-of-Three becomes Rule-of-Five with C++11?

**"Rule-of-Three becomes Rule-of-Five with C++11?" C++. StackOverflow. 11 May 2014 <http://stackoverflow.com/questions/4782757/rule-of-three-becomes-rule-of-five-with-c11>.**

Each class should explicitly define exactly one of the following set of special member functions:

* None
* Destructor, copy constructor, copy assignment operator

In addition, each class that explicitly defines a destructor may explicitly define a move constructor and/or a move assignment operator.

Usually, one of the following sets of special member functions is sensible:

* None (for many simple classes where the implicitly generated special member functions are correct and fast)
* Destructor, copy constructor, copy assignment operator (in this case the class will not be movable)
* Destructor, move constructor, move assignment operator (in this case the class will not be copyable, useful for resource-managing classes where the underlying resource is not copyable)
* Destructor, copy constructor, copy assignment operator, move constructor (because of copy elision, there is no overhead if the copy assignment operator takes its argument by value)
* Destructor, copy constructor, copy assignment operator, move constructor, move assignment operator

Note that move constructor and move assignment operator won't be generated for a class that explicitly declares any of the other special member functions, that copy constructor and copy assignment operator won't be generated for a class that explicitly declares a move constructor or move assignment operator, and that a class with a explicitly declared destructor and implicitly defined copy constructor or implicitly defined copy assignment operator is considered deprecated. In particular, the following perfectly valid C++03 polymorphic base class

```cpp
struct C {
    virtual ~C() { }   // allow subtype polymorphism
};
```

should be rewritten as follows:

```cpp
struct C {
    C(C const &) = default;
    C(C &&) = default;
    C &operator=(C const &) & = default;
    C &operator=(C &&) & = default;
    virtual ~C() { }
};
```

A bit annoying, but probably better than the alternative (automatic generation of all special member functions).

In contrast to the Rule of the Big Three, where failing to adhere to the rule can cause serious damage, not explicitly declaring the move constructor and move assignment operator is generally fine but often suboptimal with respect to efficiency. As mentioned above, move constructor and move assignment operators are only generated if there is no explicitly declared copy constructor, copy assignment operator or destructor. This is not symmetric to the traditional C++03 behavior with respect to auto-generation of copy constructor and copy assignment operator, but is much safer. So the possibility to define move constructors and move assignment operators is very useful and creates new possibilities (purely movable classes), but classes that adhere to the C++03 Rule of the Big Three will still be fine.

For resource-managing classes you can define the copy constructor and copy assignment operator as deleted (which counts as definition) if the underlying resource cannot be copied. Often you still want move constructor and move assignment operator. Copy and move assignment operators will often be implemented using swap, as in C++03. If you have a move constructor and move assignment operator, specializing ```std::swap``` will become unimportant because the generic ```std::swap``` uses the move constructor and move assignment operator if available, and that should be fast enough.

Classes that are not meant for resource management (i.e., no non-empty destructor) or subtype polymorphism (i.e., no virtual destructor) should declare none of the five special member functions; they will all be auto-generated and behave correct and fast.

## ```noexcept``` qualifier

The ```noexcept``` qualifier should be used on all constructors and assignment operators (when applicable). Throwing exceptions on construction and assignment should be avoided if possible.

## Explicit lvalue assignment operator

As a rule of thumb, the assignment operator for each class should be written to explicitly disallow for assignment to an rvalue. To see why, note that the following code compiles without a hitch:

```cpp
struct C {
    C &operator=(C const &that) {
        // Do some stuff...
        return *this;
    }
};

int main() {
    C c;
    C{} = c; // Assign to rvalue! Did we really mean to do this?
    return 0;
}
```

It is seldom the case that the user wants to assign to an rvalue, and as such (at least most of the time), the user should expect a compile-time error. Therefore, it is generally recommended to use the function signature

```cpp
C &operator=(C const &that) &;
```

instead. Without the presence of the corresponding rvalue function, this has an effect equivalent to explicitly deleting the rvalue assignment operator by

```cpp
C &operator=(C const &that) && = delete;
```

Naturally, when one wants to delete the assignment operator entirely, there is no need to distinguish between lvalues and rvalues:

```cpp
C &operator=(C const &that) = delete;
```

# Passing by const reference only

Consider the following struct:

```cpp
struct C {
    X const * const x;

    C(X const &x) : x(&x) {
    }

    C(C const &) = delete;
    C &operator=(C const &) = delete;

    void f() const {
        x->g(); // g is of type void (X::*)() const
    }
};
```

The semantics of this class are simple. A reference to an object of type ```X``` is provided in the construction of ```C```. Clearly, the semantics of ```C``` are such that it should not be constructed with an rvalue, as demonstrated by the following example:

```cpp
int main() {
    X x;
    C c1( x );
    c.f(); // Works as desired

    C c2( X{} );
    // X{} will have been destroyed by now!
    c2.f(); // Undefined behaviour :-(

    return 0;
}
```

To circumvent this problem, one should instead use the following constructor (in lieu of the one above) to disallow for rvalue references:

```cpp
template <typename T>
C(T &x) : x(&x) {
}
```

Now, if we try to compile ```C c( X{} )```, the compiler should produce a complaint about a lack of constructor satisfying those requirements.

# Returning polymorphic instances

Consider the following example:

```cpp
struct Animal {
    virtual ~Animal() {
    }

    Animal(const Animal &that) = delete;
    Animal &operator=(const Animal &that) = delete;

    virtual void speak() const = 0;
};

struct Cat : public Animal {
    virtual void speak() const {
        std::cout << "Meow" << std::endl;
    }
}

struct Dog : public Animal {
    virtual void speak() const {
        std::cout << "Woof" << std::endl;
    }
}

struct AdoptionCentre {
    virtual ~AdoptionCentre() {
    }

    AdoptionCentre(const AdoptionCentre &that) = delete;
    AdoptionCentre &operator=(const AdoptionCentre &that) = delete;

    virtual Animal *animal();
};

struct CatAdoptionCentre : public AdoptionCentre {
    virtual Animal *animal() {
        return new Cat;
    }
};

struct DogAdoptionCentre : public AdoptionCentre {
    virtual Animal *animal() {
        return new Dog;
    }
};
```

The problem with this code is that as a user calling ```c()```, it is not obvious whether or not one should delete the pointer after return. An example of proper use of the above code is as follows:

```cpp
int main() {
    AdoptionCentre *adoptionCentre = new DogAdoptionCentre;

    Animal *animal = adoptionCentre.animal();
    animal->speak();
    delete animal;
    // The user never explicitly used the new keyword on animal,
    // but they are expected to delete it. This is bad design!

    delete adoptionCentre;

    return 0;
}
```

It is unfair to expect the user to know in advance when anonymous resources (such as the above) need to be freed. There are two solutions to this problem.

## Using ```std::unique_ptr```

```cpp
struct AdoptionCentre {
    virtual ~AdoptionCentre() {
    }

    AdoptionCentre(const AdoptionCentre &that) = delete;
    AdoptionCentre &operator=(const AdoptionCentre &that) = delete;

    virtual std::unique_ptr<Animal> animal();
};

struct CatAdoptionCentre : public AdoptionCentre {
    virtual std::unique_ptr<Animal> animal() {
        return std::unique_ptr<Animal>(new Cat);
    }
};

struct DogAdoptionCentre : public AdoptionCentre {
    virtual std::unique_ptr<Animal> animal() {
        return std::unique_ptr<Animal>(new Dog);
    }
};
```

This revised code can be used as follows:

```cpp
int main() {
    AdoptionCentre *adoptionCentre = new DogAdoptionCentre;

    std::unique_ptr<Animal> animal = adoptionCentre.animal();
    animal->speak();
    // No need to explicitly delete anything; the underlying
    // pointer is deleted when animal goes out of scope

    delete adoptionCentre;

    return 0;
}
```

## Using a wrapper class

```cpp
class AdoptedAnimal {

    std::unique_ptr<Animal> animal;

public:

    AdoptedAnimal(std::unique_ptr<Animal> animal)
            : animal( std::move(animal) ) {
    }

    // No copies allowed!
    AdoptedAnimal(const AdoptedAnimal &that) = delete;
    AdoptedAnimal &operator=(const AdoptedAnimal &that) = delete;

    AdoptedAnimal(AdoptedAnimal &&that)
            : animal( std::move(that.animal) ) {
    }

    AdoptedAnimal &operator=(AdoptedAnimal &&that) {
        animal = std::move(that.animal);
        return *this;
    }

    void speak() {
        animal->speak();
    }
};
```

Our Adoption classes become:

```cpp
struct AdoptionCentre {
    virtual ~AdoptionCentre() {
    }

    AdoptionCentre(const AdoptionCentre &that) = delete;
    AdoptionCentre &operator=(const AdoptionCentre &that) = delete;

    virtual AdoptedAnimal animal();
};

struct CatAdoptionCentre : public AdoptionCentre {
    virtual AdoptedAnimal animal() {
        return AdoptedAnimal( std::unique_ptr<Animal>(new Cat) );
    }
};

struct DogAdoptionCentre : public AdoptionCentre {
    virtual AdoptedAnimal animal() {
        return AdoptedAnimal( std::unique_ptr<Animal>(new Dog) );
    }
};
```

The benefit of this approach is that the user never needs to use ```std::unique_ptr```:

```cpp
int main() {
    AdoptionCentre *adoptionCentre = new DogAdoptionCentre;

    AdoptedAnimal animal = adoptionCentre.animal();
    animal.speak();
    // No need to explicitly delete anything; the underlying
    // pointer is deleted when animal goes out of scope

    delete adoptionCentre;

    return 0;
}
```

However, extra work is required in creating the wrapper class.