## Static Variables

> Definition : variables declared as static. They are initialized only once. This means that they have separate storage apart from any other objects in the class. Cannot be initialized by use of constructors.

```

// C++ program to demonstrate static
// variables inside a class
  
#include<iostream>
using namespace std;
  
class GfG
{
public:
    static int i;
      
    GfG()
    {
        // Do nothing
    };
};
  
int GfG::i = 1;
  
int main()
{
    GfG obj;
    // prints value of i
    cout << obj.i; 
}
Output:

1

```

> Source : https://www.geeksforgeeks.org/static-keyword-cpp/?ref=gcse

## Static functions in a class

> Definition : Functions within a class that are declared as being static and do not depend on the object of the class. Static member functions can only access static data members or static member functions. This means that they are unable to access non-static data members and member functions of a class.

> Source : https://www.geeksforgeeks.org/static-keyword-cpp/?ref=gcse