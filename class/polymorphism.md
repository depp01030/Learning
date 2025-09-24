# Polymorphism 多態

- 靜態多態： 函數重載，預算符重載
    - 函數地址早綁定，編譯階段就確定了
- 動態多態： 派生類和虛函數實現 "runtime" 多態
    - **如果沒有用virtual建立vftable，就算用指針還是一樣會是compile階段綁定**
    - 函數地址晚綁定，運行階段才確定
        - 編譯器階段：
            - 幫每個類別建立一張 vtable（「函式插槽表」）。
            - 物件中隱藏一個 vptr（指向該類的 vtable）。
        - 執行階段：
            - 當物件被建構時，建構子會把 vptr 初始化為對應類別的 vtable。
            - 呼叫虛函式時 → 透過 vptr → 找 vtable 中對應的函式位址 → 跳轉。
    - 條件：
        - 有繼承關係
        - 子類 override 父類虛函數
    
- 範例
    ```cpp

    class Animal{
    public :
            void speak(){ cout << "animal speak";};
    };
    class Cat: public Animal{
    public:
            void speak() override { cout << "cat speak";};

    };
    // 地址在編譯階段綁定，所以會是animal speak
    // 想讓貓說話，那就需要在運行階段才綁定地址
    void doSpeak(Animal &animal){
        animal.speak();
    }

    {
        Cat cat;
        doSpeak(cat); //Animal Speak
    }
    ```

- 調整：讓speak 做到runtime 綁定地址
    ```cpp
    
    class Animal{
    public :
            //加入virtual
            virtual void speak(){ cout << "animal speak";};
    };
    ```
- 原理（非常重要！）
    - 當使用virtual function時，此function會被建立在一個vftable中。
    - 物件被實例化時，根據實例方式，vftable就建立好了，其中的speak function指向哪種 也會被決定。
        - &Animal::speak or &Cat::speak
    ![alt text](image-3.png)

    ```cpp
    Cat cat;
    Animal ＆animal = cat;
    animal.speak(); // cat speak 因為vftable早就被初始化了
    // Note!!
    Animal animal2 = cat; // 這裡會呼叫值拷貝，導致object slicing.
    animal2.speak(); // animal speak
    ```

- 純虛函數
    - 鑒於父類中的虛函數通常是無意義的，因此可以將其改為純虛函數
    - virtual type func (參數) = 0;
    - 當類中有純虛函數，這個累也稱為抽象類
    - 無法實例化
    - 子類也必須重寫抽象類中的純虛函數，否則也屬於抽象類（無法實例化）

    ```cpp

    class AbstractDrinking{
    public:
        virtual void Boil() = 0;
        virtual void PourIntoCup() = 0;
        virtual void setTemperature(int temperature) = 0;
        void makeDrink(int temp){
            Boil();
            PourIntoCup();
            setTemperature(temp);

        }

    }
    ```

- 虛析構 和 純虛析構
    - 多態使用時，如果子類中有屬性建到heap，父類指針無法調用子類析構去釋放。
    - 純虛析構一樣會導致抽象類（無法實作） 
    ```cpp
    // 
    /* 
    // in Animal
    ~Animal();
    // in Cat
    String* m_Name;
    ~Cat();
    
    */
    Animal * animal_ptr = new Cat("Tom");
    animal_ptr->speak();
    delete animal_ptr;
    // Animal 析構調用
    // 沒了！不會調用Cat 析構！
    // 此為：父類指針不會調用子類析構。
    // 但如果m_Name定義在父類就可以被父析構解決
    ```
    
    - 解決方法

    ```cpp
    virtual ~Animal()
    ``

    - 純虛析構
        - 因為父類也需要被析構，所以要額外做實現
        ```cpp
        virtual ~Animal() =0;
        Animal::~Animal(){};
        ```
