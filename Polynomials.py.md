The [Polynomials.py](https://github.com/Jizukiru/bad-at-math/blob/main/Polynomials.py) program is a Python application with many uses (and probably more to come). As of this version of the wiki page its functions are:
>1. Solving quadratic equations (`ax^2 + bx + c = 0`) in the Real domain by calling the `QuadraticCalculator()` function (Making the program find Complex roots is under consideration but is bottlenecked by my insufficient knowledge of complex numbers and their applications in computers).

This part of the application accepts 3 integers as input and will output two roots `x1 and x2` if the equation's discriminant is above 0, the root `x` if the discriminant is equal to 0 or no root if the discriminant is below 0. All cases will also output the discriminant. 

The limitation of only using ints is due to the interpreter throwing a TypeError in other cases. Should a fix be found, it will be implemented.

In the case where the first modifier is 0, meaning the equation is actually of the form `ax + b = 0` the program checks if the second modifier is 0. If the condition is true, the equation is either impossible or an identity (`0x = -b` or `0x = 0`, respectively). The program does not check which of the 2 cases is true but notifies the user that the polynomial is not a valid equation and that it belongs to one of the two forms. If the second modifier is not 0, the program outputs the solution `x = -b/a`

> 2. Perform one factorization of a polynomial P(x) of the n-th degree using [Horner's Method](https://en.wikipedia.org/wiki/Horner%27s_method), provided the user knows one root of the polynomial by calling the `Horner()` function

This part of the application accepts the degree of the polynomial (`n`) as input, then asks the user to enter `n+1` modifiers of the polynomial and the root `r` of the expression. It then applies Horner's method to produce as output the equality `P(x) = (x-r)F(x)`, where `F(x)` is the result of the method, as output

The input is limited to only integers, in both the modifiers, root and degree of the polynomial. It is also not capable of accurately producing results when `P(r)` is not equal to 0 as the possibility of a remainder is not taken into account.
This function's source code is seriously ugly and uses many band-aid solutions for problems than can probably be handled with more elegance and effectiveness (see anything using the degree of the polynomial (var named `PolyOrder`)). There will be attempts to improve the code both in function and legibility.

The above functions are selected by the user during the first iteration of the application and after any function runs to completion by calling the `SelectOperation()` function. The function often uses recursion to send the user to operation selection. `SelectOperation()` includes a "help" section where the available operations and their use can be shown to the user
