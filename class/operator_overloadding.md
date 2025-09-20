# operator overloadding (運算符重載)

- 可以透過member function 重載
- 也可以透過global function 重載
- 運算符重載，也可以做到函式重載

- member function overridding
    ```cpp
    Person operator+(Person &p){
        Person temp;
        temp.m_A = this->m_A + p.m_A;
        temp.m_B = this->m_B + p.m_B;
        return temp;
    }
    Person p3 = p3.operator+(p2); // 本質上是這樣
    Person p3 = p1 + p2;          // 可以簡化成這樣
    ```

- global function overridding

    ```cpp
    Person operator+(Person &p1, Person &p2){
        Person temp;
        temp.m_A = p1.m_A + p2.m_A;
        temp.m_B = p1.m_B + p2.m_B;
        return temp;
    }
    Person p3 = operator+(p1, p2); // 本質上是這樣
    Person p3 = p1 + p2;           // 可以簡化成這樣
    ```

## 常見：

- 左移運算符 '<<'
    - 通常通常不會利用成員函數重載，因為無法實現cout在左側的概念
    ```cpp
    p.operator<<(cout) // 本質上是 p << cout
    ```
    - 以全局函數重載
    ```cpp
    ostream & operator<<(ostream &out, Person& p){
        //本質上 operator<<(cout, p)
        //簡化成 cout << p
        out << p.m_A << ", " << p.m_B;
        return cout; //返回一個引用，是為了達到鏈式輸出的效果
    }
    ```
    - 如果是輸出私有變數了話，記得加友元
    ```cpp
    class Person{
        friend ostream & operator<<(ostream &cout, Person& p)
    }
    ```
- 遞增運算符 '++'
    - 前置++
    ```cpp
    MyInt& operator++(){
        // 先++
        m_Num++;
        // 再返回
        return *this;
    }
    ```
    - 後置++
    ```cpp
    // 要用不同傳入參數，作為重載的區分
    MyInt operator++(int){
        // 先返回
        MyInt tmp = *this //紀錄當前
        // 再++
        m_Num++;
        return tmp;
    }
    ```
- 賦值運算符'='
    - 問題：創建函數時，c++會預設建一個做淺拷貝的賦值函式。若有屬性是指針，在析構時會重複釋放
    - 所以透過重載賦值運算符解決
    ```cpp
    int * m_age;
    Person& operator=(Person &p){//為了鏈式寫法，返回自身
        // 編譯器預設提供的是淺拷貝
        // m_Age = p.m_Age; //->會有重複釋放的問題
        if (m_Age != NULL){ //先釋放原本有的空間
            delete m_Age;
            m_Age = Null
        }
        //提供深拷貝
        m_Age = new int(*p.m_Age); //申請一塊空間來放輸入值，並指向
        // 為什麼不能 *m_Age = *p.m_Age？
        // -> 深拷貝的概念，不是單純的值的更新。而是完整重建對方的記憶體空間
        //    這種寫法，在m_Age是陣列時，只會更新到第一個位置的值！

    }
    ```
    
 
- 函數調用符 '()'（又稱仿函數functor)



