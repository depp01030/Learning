#Class
- 預設添加函數
![alt text](image-1.png)
- 權限問題
    - private //default
    - protect
    - public 
- 構造函數
    - 構造函數
    - 析構函數
    - 拷貝構造函數
    ```cpp
    {
        // 建立方式
        // 2.1 括號法 (常用)
        Person p1(10);

        // 注意：呼叫無參構造函數時不能加括號，否則會被編譯器誤認為是函數聲明
        // Person p2();  // ⚠️這樣會被誤認為函數聲明，而不是物件

        // 2.2 顯示法
        Person p2 = Person(20);
        Person p3 = Person(p2);

        // 2.3 隱式轉換法
        Person p4 = 30;   // 等同於 Person p4 = Person(30);
        Person p5 = p4;   // 等同於 Person p5 = Person(p4);

        // 注意：不能利用 括號構造函數 直接初始化一個匿名對象給另一個物件
        // Person p5(p4);  // ⚠️這樣會被當作物件聲明
    }
    ```
- C++中拷貝構造函數調用的時機通常有三種情況
    - 使用一個已經創建完畢的對象來初始化一個新對象  
    - 值傳遞的方式給函數參數傳值  
    - 以值方式返回局部對象

- 深拷貝 vs 淺拷貝
**深拷貝，本質上是將對方記憶體空間，完整的複製一份給我。而不是單純值改變**

    - 在遇到array的情境時，如果只單存的做指針指向的值的改變，會只更新第一個元素

    ```cpp
    // 模擬兩個物件各自有一塊陣列
    int* m_Age = new int[5]{1, 2, 3, 4, 5};
    int* p_Age = new int[5]{10, 20, 30, 40, 50};

    // ❌ 錯誤：只會複製第一個元素
    *m_Age = *p_Age;
    cout << "只改第一格: ";
    for (int i = 0; i < 5; i++) cout << m_Age[i] << " ";
    cout << endl;

    // ✅ 正確：完整深拷貝
    delete[] m_Age;                // 先釋放舊空間
    m_Age = new int[5];            // 配置新空間
    for (int i = 0; i < 5; i++) {  // 複製整個陣列
        m_Age[i] = p_Age[i];
    }

    cout << "完整深拷貝: ";
    for (int i = 0; i < 5; i++) cout << m_Age[i] << " ";
    cout << endl;

    delete[] m_Age;
    delete[] p_Age;
    ```
![alt text](image.png)
    - 重複釋放的問題
    - 為了解決重複釋放，要new一個heap 記憶體空間
    - 預設的賦值函式是用淺拷貝，在遇到屬性是指針時，也會有問題
    ```cpp
    Point::Point(const Point &p) { //拷貝函數, m_size 是指針
    m_x = p.m_x;
    m_y = p.m_y;
    if (p.m_size != nullptr) {
        // m_size = p.m_size // 預設，這樣會指向同一個位置，會發生重複釋放。
        m_size = new int (*p.m_size);
    }
    // m_size = p.m_size;
    cout << "call copy constructor" << endl;
    }
    ```