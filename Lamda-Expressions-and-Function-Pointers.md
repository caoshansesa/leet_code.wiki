**Function objects,** some variables are objects, but used as functions

```cpp

struct Square_Functor{
    void operator()(int x) { std::cout << x * x < endl;}                                                                            
};                                                                                                   
int main()
{   
   Square_Functor square;
   square(4);   // this is a function object. it is a object, but it was used as a function
                // This will be what Lamda function will be created into                             
}                             

```


The use of **lamda expression** is the compiler create un-named function objects from the lamda expression

```cpp
std::vector<int> vector1 {1,2,3,4,5};
std::vector<string> vecter2 { "Shan", "test"};

std::for_each(vecter1.begin(), vecter1.end(), [] (int x) { std::cout << x <<endl; }

std::for_each(vecter2.begin(), vecter2.end(), [] (std::string s) { std::cout << s <<endl; }
```

Lamda Format

```cpp
      ["capture List"]("parameters") -> return_type specifiers { "Implementation"}
      // [] This defines the beginning of the lambda expression and is also the **capture list** 
      // that allows us to capture the context or the 
      // closure in which the Lambda Expression executes. 
      // Depending on what we put in these square brackets, we can tell the compiler what 
      // elements we want to capture and whether by value or reference.

      // return_type:

      // specifiers: specifiers such as const



```