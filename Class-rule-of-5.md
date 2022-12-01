#include <iostream>
#include <vector>
using namespace std;
/*
//Rule of 0, Rule of 3, Rule of 5 - Behind the scene view of what compiler 
does.
compiler generates:
- default constructor => X one;
- copy constructor => X two(one);
- copy assignment operator => X two = one;
- destructor
in C++ 11, we added 2 more
- move constructor
- move assignment operator
class X { }; //compiler generated a bunch of functions by default!
class Y {
public:
Y() = default;
Y(Y const& other) = default;
Y& operator= (Y const& other) = default;
Y(Y && other) = default;
Y& operator= (Y && other) = default;
~Y() = default;
};
//class X and Y are essentially the same as compiler generates all of 
these for you.
//Replace "default" with "delete", which will prevent compiler from 
generating these for you.
//int a = b + c; //temporaries are used for answers to your computations
// a = sqrt(20);
//You can use && for eValue references which allow you toa access those 
temporaries.
//C++ core guidelines state:
//"If you can avoid defining default operations, do"
//Reason: cleanest semantics to let compiler do it for you:
//This is known as Rule of 0.
//Reminders:
//If you write any of these, compiler TRIES to write the others for you
//- copy constructor, copy assignment operator, destructor
//If you write any of these, compiler DOES NOT GUARANTEE  default 
constructor
//- copy constructor, overloaded constructor, move constructor
//If you write any of these, compiler DOES NOT WRITE any of other 5 => 
enforces rule of 5
//- move constructor, move assignment operator
*/
class DynamicArray{
private:
size_t m_size;
int * m_arr;
public:
explicit DynamicArray(size_t size){
m_size = size;
m_arr = new int[m_size]{0};
}
DynamicArray(const DynamicArray &o){
cout<<"copy constructor"<<endl;
m_size = o.m_size;
m_arr = new int [m_size];
for(size_t ii=0; ii<m_size;++ii)
m_arr[ii] = o.m_arr[ii];
}
DynamicArray& operator= (const DynamicArray &o){
cout<<"assignment operator"<<endl;
if( &o != this) {
delete[] m_arr;
m_size = o.m_size;
m_arr = new int [m_size];
for(size_t ii=0; ii<m_size;++ii)
m_arr[ii] = o.m_arr[ii];
}
return *this;
}
DynamicArray(DynamicArray &&o){
cout<<"move constructor"<<endl;
m_size = o.m_size;
m_arr = o.m_arr;
o.m_size = 0;
o.m_arr = nullptr;
}
DynamicArray& operator= (DynamicArray &&o){
cout<<"move assignment operator"<<endl;
if( &o != this) {
delete[] m_arr;
m_size = o.m_size;
m_arr = o.m_arr;
o.m_size = 0;
o.m_arr = nullptr;
}
return *this;
}
~DynamicArray(){
delete[] m_arr;
}
size_t get_size() const { return m_size;}
};
int main(void) {
cout << "Start!" << endl;
DynamicArray d1(100);
DynamicArray d2(d1);
//DynamicArray d3 = d1; //uses copy constructor
DynamicArray d3(100); d3 = d1; //deafult operator= in shallow copy 
causing double free error
//DynamicArray* d3 = new DynamicArray(100); *d3 = d1;
cout<<d1.get_size()<<endl;
DynamicArray d4(move(d1));
cout<<d1.get_size()<<endl;
cout<<d4.get_size()<<endl;
d1 = move(d4);
cout<<d1.get_size()<<endl;
cout<<d4.get_size()<<endl;
cout << endl << "Bye" << endl;
}