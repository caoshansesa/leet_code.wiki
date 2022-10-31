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