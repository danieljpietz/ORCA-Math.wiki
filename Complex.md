# Class: Complex <class T>


## Overview

<p>This class stores values in the form _a+bi_ where _i_ = sqrt(-1).
The type of _a_ and _b_ are defined as the template argument _T_ upon declaration. </p>

## Members

### Protected:

<p>T _real: Real component of complex number</p>
<p>T _imag: Imaginary component of complex number.</p>

### Public Constructors:

<p> Complex(): Default constructor for Complex class. Real and imaginary components of number are set to 0. </p>

Ex: `Complex<float> c1;`

<p> Complex(std::initializer_list<T> _castValues): Casted constructor from array of values. Throws `ORCAExcept::BadDimensionsError()` if _castValues has a length grater than 2.  </p>

Ex: `Complex<float> c1 = {1,2};`

<p> Complex(T real, T imag): Defined constructor for complex class. Real an imaginary components are set to respective arguments </p>

Ex: `Complex<float> c1(1,2);`

<p> template<class T1>
    explicit Complex(T1 cast) Casted constructor for non complex type </p>

Ex: `Complex<float> c1 = 1;`

<p> template<class T1>
    Complex(Complex<T1> cast) Casted constructor between complex types </p>

Ex: `Complex<int> c1(1,2);
Complex<float> c2 = c1;`

### Public Getters:

<p> T real() const: returns the real component of the complex number <\p>
<p> T re() const: returns the real component of the complex number <\p>
<p> T imag() const: returns the imaginary component of the complex number <\p>
<p> T im() const: returns the real component of the complex number <\p>
<p> Complex<T> conj() const: Returns the conjugate of the complex number <\p> 

## Unit Tests

[Complex-Tests.cpp](https://github.com/danieljpietz/ORCA-Math/blob/master/Unit%20Tests/Complex-Tests.cpp) provides 100 percent code coverage for version 1.0.0a of Complex.hpp 
