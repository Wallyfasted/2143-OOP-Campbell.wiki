## Member Variable

> Definition : is a variable that is associated with a specific object, is accessible for all of its methods/member-functions.  

> Code Example : 
```
class Foo {
    int bar; // Member variable
  public:
    void setBar(const int newBar) { 
      bar = newBar;
    }
};

int main () {
  Foo rect; // Local variable

  return 0;
}
```

> Source : https://en.wikipedia.org/wiki/Member_variable