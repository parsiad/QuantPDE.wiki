## UNIX-like (i.e. Linux, OS X, etc.)

First, make sure **CMake** and the **Eigen3 headers** are installed on your system. For example, on **Ubuntu**, you can install these using ```sudo apt-get install cmake libeigen3-dev```.

Then, simply run the following commands:
```
git clone https://github.com/parsiad/QuantPDE.git
cd QuantPDE
cmake .
sudo make install
```