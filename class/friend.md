# friend (友元)

- 目的：讓私有變數被外部訪問

```cpp

class Building{
    // 使 friend 可以訪問Building 的private
    friend void globalFunc(Building *building);
    friend class FriendClass;
    friend void SpecificFriendClass::specificFunc();
    public
    private
}
```