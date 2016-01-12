(unfinished)

### Design Principle
- Keep header only
- Minimize dependencies to other libraries

### Coding Rules
- Conform to C++11 standard
    - tiny-cnn should be compiled with ```-Wall -Wextra -Wpedantic -Werror```
- First-class Windows support
    - To support Visual Studio compiler, tiny-cnn doesn't use some of C99 and C\+\+11 features which Visual Studio 2012 doesn't support.
reference:[Support For C\+\+11/14/17 Features (Modern C\+\+)](https://msdn.microsoft.com/en-us/library/hh567368.aspx)

- use SCREAMING_SNAKE_CASE with prefix ```CNN_``` for macro name
- use snake_case for other names
- throw ```nn_error``` or subclass of ```nn_error``` in error
