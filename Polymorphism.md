## Polymorphism

> Definition : "The ability to have many forms" 

>![](https://media.geeksforgeeks.org/wp-content/uploads/20200703160531/Polymorphism-in-CPP.png)

### Compile Time

> Definition : Polymorphism that is executed when the program is compiled. 

> #### Function/Operator Overloading

> Source : https://www.geeksforgeeks.org/polymorphism-in-c/?ref=lbp

### Runtime  

> Definition : Polymorphism that accurse during the runtime of the program. 

> #### Function Overriding 

> Definition : When a derived class has a different method definition than what is found is the base class. This means that the base function is overridden.

> > 
```
#include <bits/stdc++.h>
using namespace std;
  
class base
{
public:
    virtual void print ()
    { cout<< "print base class" <<endl; }
   
    void show ()
    { cout<< "show base class" <<endl; }
};
   
class derived:public base
{
public:
    void print () //print () is already virtual function in derived class, we could also declared as virtual void print () explicitly
    { cout<< "print derived class" <<endl; }
   
    void show ()
    { cout<< "show derived class" <<endl; }
};
  
//main function
int main() 
{
    base *bptr;
    derived d;
    bptr = &d;
       
    //virtual function, binded at runtime (Runtime polymorphism)
    bptr->print(); 
       
    // Non-virtual function, binded at compile time
    bptr->show(); 
  
    return 0;
} 
Output:

print derived class
show base class
```

> Source : https://www.geeksforgeeks.org/polymorphism-in-c/?ref=lbp