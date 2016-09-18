c++
#namespace
```
using namespace std;
using std::x
```
#constructor
## Default constructors
```
ClassName() = delete ;  (3) (since C++11)
ClassName() = default ; (4) (since C++11)
```
[ref](https://msdn.microsoft.com/en-us/library/dn457344.aspx)
## explicit constructors
```
struct Foo {
    int mem;
    explicit Foo(int n) : mem(n) {}
};
Foo f(2); // f is direct-initialized:
// constructor parameter n is copy-initialized from the rvalue 2
// f.mem is direct-initialized from the parameter n
//  Foo f2 = 2; // error: constructor is explicit
```

#destructor
## private&protected destructor
If the base class destructor is private or protected then you cannot call delete through the base-class pointer.
But a protected, non-virtual destructor seems to be a bug waiting to happen. Assuming you do not provide a destroy() function, you have to eventually make the dtor public.
destructor声明为private/protected，阻止使用者从基类指针去析构，这样将对象的创建和使用分开，设计上比较合理。

#rtti
## undefined reference to 'typeinfo for android::MediaSource'
This can also happen when you mix -fno-rtti and -frtti code. Then you need to ensure that any class, which type_info is accessed in the -frtti code, have their key method compiled with -frtti. Such access can happen when you create an object of the class, use dynamic_cast etc.
Possible solutions for code that deal with RTTI and non-RTTI libraries:

a) Recompile everything with either -frtti or -fno-rtti 
b) If a) is not possible for you, try the following: