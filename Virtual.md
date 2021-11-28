## Virtual Functions

> Definition : Functions are declared within a base class that is labeled as virtual that will be overridden in a derived class. Virtual is used when runtime polymorphism/overriding is necessary.
Pointers are used in the driver code to make sure that runtime polymorphism takes place.

```

// CPP program to illustrate
// concept of Virtual Functions
 
#include <iostream>
using namespace std;
 
class base {
public:
    virtual void print()
    {
        cout << "print base class" << endl;
    }
 
    void show()
    {
        cout << "show base class" << endl;
    }
};
 
class derived : public base {
public:
    void print()
    {
        cout << "print derived class" << endl;
    }
 
    void show()
    {
        cout << "show derived class" << endl;
    }
};
 
int main()
{
    base* bptr;
    derived d;
    bptr = &d;
 
    // virtual function, binded at runtime
    bptr->print();
 
    // Non-virtual function, binded at compile time
    bptr->show();
}
Output:  

print derived class
show base class
```

> Source : https://www.geeksforgeeks.org/virtual-function-cpp/?ref=gcse