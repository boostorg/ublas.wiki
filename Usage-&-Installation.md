Boost.uBlas is a header only library. You only need to include the right headers and take care of the dependencies.

## Prerequisites
Make sure you have a C++ compiler that supports C++17 (master) and C++20 (develop)
```
g++ --version
# g++ (Ubuntu 10.3.0-1ubuntu1~20.04) 10.3.0
```
or 
```
clang++ --version
#Ubuntu clang version 11.0.0-2~ubuntu20.04.1
```

## Standalone
The 
### on Linux
Clone the ublas project
```bash
git clone git@github.com:boostorg/ublas.git
cd ublas
```
Switch to the master [branch](https://github.com/boostorg/ublas/tree/master)
```bash
git checkout master
```

Try out an example:
```bash
cd examples/tensor
g++ -std=c++20 simple_expressions.cpp -I../../include -o simple_expressions
g++ -std=c++20 instantiate_tensor.cpp -I../../include -o instantiate_tensor
```

### on Mac

## How do I install uBlas together with Boost.

### on Linux

### on Mac
