## Friends

> Definition : **Friend** is a access modifier that allows one class or method to access the private and protected data members of another class. Only the **friend** class/method can access the privates of the other class. This means that the other class cannot access the private data members of the **friend** class. The **friend** keyword also cannot be applied when inheritance is needed. 

> Example Code : 
> > **Class Friend** Example
```
#include <iostream>
class A {
private:
    int a;
 
public:
    A() { a = 0; }
    friend class B; // Friend Class
};
 
class B {
private:
    int b;
 
public:
    void showA(A& x)
    {
        // Since B is friend of A, it can access
        // private members of A
        std::cout << "A::a=" << x.a;
    }
};
 
int main()
{
    A a;
    B b;
    b.showA(a);
    return 0;
}
Output: 

A::a=0;
```
> > **Friend Function** Example
```
#include <iostream>
 
class B;
 
class A {
public:
    void showB(B&);
};
 
class B {
private:
    int b;
 
public:
    B() { b = 0; }
    friend void A::showB(B& x); // Friend function
};
 
void A::showB(B& x)
{
    // Since showB() is friend of B, it can
    // access private members of B
    std::cout << "B::b = " << x.b;
}
 
int main()
{
    A a;
    B x;
    a.showB(x);
    return 0;
}
Output: 

B::b = 0
```

> Source : https://www.geeksforgeeks.org/friend-class-function-cpp/?ref=gcse