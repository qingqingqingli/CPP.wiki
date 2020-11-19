
### clang-tidy tool
clang-tidy is a clang-based C++ "linter" tool. Its purpose is to provide an extensible framework fo diagnosing and fixing typical programming errors, like style violations, interface misuse, or bugs that can be deduced via static analysis

### clang-tidy readability-string-compare

> [link](https://clang.llvm.org/extra/clang-tidy/checks/readability-string-compare.html)

Finds string comparisons using the compare method.

A common mistake is to use the string’s ````compare```` method instead of using the equality or inequality operators. 

The compare method is intended for ```sorting functions``` and thus returns a negative number, a positive number or zero depending on the lexicographical relationship between the strings compared. 

If an equality or inequality check can suffice, that is recommended. This is recommended to ```avoid the risk of incorrect interpretation of the return value``` and to simplify the code. The string equality and inequality operators can also be ```faster``` than the compare method due to early termination.

### resources
- [clion tips](http://www.cplusplus.com/articles/L0pk4iN6/)
- [clion tutorial on CMake file](https://www.jetbrains.com/help/clion/quick-cmake-tutorial.html#boost)
- [debugging in clion](https://blog.jetbrains.com/clion/2015/05/debug-clion/)
- [clang-tidy tool](https://clang.llvm.org/extra/clang-tidy/index.html)
- [clion shortcuts reference card - mac](https://resources.jetbrains.com/storage/products/clion/docs/CLion_ReferenceCard_mac.pdf)
- [clion shortcuts reference card](https://resources.jetbrains.com/storage/products/clion/docs/CLion_ReferenceCard.pdf)

