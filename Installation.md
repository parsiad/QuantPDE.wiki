### Contents
 
* [Ubuntu](https://github.com/parsiad/QuantPDE/wiki/Installation#ubuntu)
* [OS X with Homebrew](https://github.com/parsiad/QuantPDE/wiki/Installation#os-x-with-homebrew)

## Ubuntu

First, install **CMake** and **Eigen3**:

```
sudo apt-get install cmake libeigen3-dev
```

Some of the examples require **JsonCpp** (this step is only required if you wish to compile those examples):

```
sudo apt-get install libjsoncpp-dev
```

Then, simply run the following commands:

```
git clone https://github.com/parsiad/QuantPDE.git
cd QuantPDE
cmake .
sudo make install # to install the library
make # to compile the examples
```

The compiled examples will appear in the ```bin``` directory.

## OS X with Homebrew

If you do not already have Homebrew, you can install it by following the instructions at http://brew.sh/.

First, install **CMake** and **Eigen3**:

```
brew install cmake
brew install eigen
```

Some of the examples require **JsonCpp** (this step is only required if you wish to compile those examples):

```
brew install jsoncpp
```

Then, simply run the following commands:

```
git clone https://github.com/parsiad/QuantPDE.git
cd QuantPDE
cmake .
sudo make install # to install the library
make # to compile the examples
```

The compiled examples will appear in the ```bin``` directory.