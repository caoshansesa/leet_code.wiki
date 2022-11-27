Object slicing is used to describe the situation when you assign an object of a derived class to an instance of a base class. This causes a loss of methods and member variables for the derived class object. This is termed as information being sliced away. For example,

```cpp
class Foo {
   int a;
};
   class Bar : public Foo {
   int b;
};
```

Since Bar extends Foo, it now has 2 member variables, a and b. So if you create a variable bar of type Bar and then create a variable of type Foo and assign bar, you'll lose the member variable b in the process. For example,

```cpp
Bar bar;
Foo foo = bar;
```


1. Object slicing can be prevented by making the base class function pure virtual thereby disallowing object creation. 

2. We can avoid the above-unexpected behavior with the use of pointers or references. Object slicing doesn’t occur when pointers or references to objects are passed as function arguments since a pointer or reference of any type takes the same amount of memory. For example, if we change the global method myfunc() in the above program to the following, object slicing doesn’t happen. 



In this case, the information in for about b is lost in a bar. This is known as member slicing.