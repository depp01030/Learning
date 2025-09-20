# functor (仿函數)

- 因為寫起來很像函數，又稱仿函
```cpp
class MyAdd
{
    public:
        int operator()(int num1, int num2){
            return num1 + num2;
        }
}


{
    MyAdd myadd;
    int added = myadd(100, 100);


}
```

- 延伸：匿名函數物件
```cpp

cout << MyAdd()(100,100) << endl;

```