# inheritance (繼承)

- 繼承權限
    - ![alt text](image-2.png)
    - public
    - protect
    - private
- 特性
    - private 會被繼承下去，只是被隱藏（還是佔空間）
- 構造 / 析構順序
    - Base construct
    - Son construct
    - son deconstruct
    - Base deconstruct

- 同名member 訪問
    - 基本概念：
        ```cpp
        // attribute
        s.m_A
        s.Base::m_A
        // function
        s.func(); //overriding
        s.Base::func();
        ```
    - 延伸：
        - 一但子類出現與父類的同名函數。則隱藏“所有”父累“的同名函數（包括overloading）
        - 靜態同理。
        ```cpp
        class F(){
            void foo(){};
            void foo(int a){};
        }
        class S(){
            void foo(){};
        }
        S s;
        s.foo(100); // 錯誤！
        ```

- 虛繼承 virtual inheritance
    - 基本上較少使用
    - 使用類似vbtable的方法，將多個父類中的同名變數放在同個位置，提供子類指針，去指向
    