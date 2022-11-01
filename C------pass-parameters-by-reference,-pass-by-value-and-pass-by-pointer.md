Not on passin vaules, we could use this on return values add int& A(&int B) is the same as int A(int B), the difference is the compiler will need to copy extra copies for int A(int B); 

# Pass parameters to functions
Here is a very interesting point for passing by reference, SO what is the difference if we pass by value, pass by reference and pass by pointer
``` cpp
class Solution {
public:
    vector<int> twoSum(vector<int>& nums, int target) {
        int n = nums.size();
        for (int i = 0; i < n; ++i) {
            for (int j = i + 1; j < n; ++j) {
                if (nums[i] + nums[j] == target) {
                    return {i, j};
                }
            }
        }
        return {};
    }
};

```

## Pass by value
This is pass by value, the value of b_1 will be passed to Func A, and with in Func A, a new variable will be created as b, which take the same size, but different memory location, this could be a potential waste of memory.
``` c++
    void A(int b)
   {
     // process b;
   }
    
    void main()
   {
      int b_1;
      A(b_1);
   }
```

## Pass by reference
This is pass by reference, the reference of b_1 will be passed to Func A, and with in Func A, no new variable b will be created, it will use the same reference of the b_1 of main function.
``` c++
    void A(int& b)
   {
     // process b;
   }
    
    void main()
   {
      int b_1;
      A(b_1); //This code will still run, but the A func will not create new func on it. 
   }
```

## Pass by pointer
This is pass by pointer, the pointer of b_1 will be passed to Func A, and with in Func A, no new variable b will be created, it will use the same reference of the b_1 of main function.
``` c++
    void A(int* b)
   {
     // process b;
   }
    
    void main()
   {
      int b_1;
      A(&b_1);
   }
```