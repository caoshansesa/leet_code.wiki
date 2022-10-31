I am trying to create a map of strings to functions. When it's a simple function, I've seen how to do this like so:
```cpp
typedef int (*GetIntFunction)(void);

int get_temp()
{
  return 42;
}

map<string, GetIntFunction> get_integer_map { { "temp", &get_temp } };

auto iter = get_integer_map.find("temp");
int val = (*iter->second()();
```

The simplest approach to us old-fashioned types is to write a function:
``` cpp
int call_it() {
    return tempModel->GetTemp();
}
```
and store that function in the map in the question:

``` cpp
map<string, GetIntFunction> get_integer_map {
    { "temp", call_it }
};
```

A newer approach is to use a lambda:
``` cpp
map<string, GetIntFunction> get_integer_map {
    { "temp", [=]() { return tempModel->GetTemp(); }
};
```
Another approach (as suggested in the comment by Kamil Cuk) is to use std::function to bind the object and the function:

```cpp
map<string, std::function<int()>> get_integer_map {
    { "temp", std::function<int()>(&TemperatureModel::GetTemp, tempModel) }
};
```
Caution: code written but not compiled; it may have errors.