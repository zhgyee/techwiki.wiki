c++
#namespace
```
using namespace std;
using std::x
```
#destructor
##private&protected destructor
If the base class destructor is private or protected then you cannot call delete through the base-class pointer.
But a protected, non-virtual destructor seems to be a bug waiting to happen. Assuming you do not provide a destroy() function, you have to eventually make the dtor public.
destructor声明为private/protected，阻止使用者从基类指针去析构，这样将对象的创建和使用分开，设计上比较合理。