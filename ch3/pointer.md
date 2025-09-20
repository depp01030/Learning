# C++ 中 `*` 與 `&` 的意義

## `*` 符號

### 1. 在宣告時：代表「指標類型」

```cpp
int* p;        // p 是指向 int 的指標
double* q;     // q 是指向 double 的指標
```

### 2. 在使用時：代表「解參考 (dereference)」

```cpp
int num = 10;
int* p = &num;    // p 儲存 num 的位址

std::cout << *p;  // 輸出 10，解參考取值
*p = 20;          // 修改 num 的值
std::cout << num; // 輸出 20
```

---

## `&` 符號

### 1. 在使用時：代表「取位址」

```cpp
int num = 10;
int* p = &num;   // &num 取得 num 的位址
```

### 2. 在宣告時：代表「引用 (reference)」

```cpp
int num = 10;
int& ref = num;  // ref 是 num 的別名

ref = 20;        // 修改 ref 等同於修改 num
std::cout << num; // 輸出 20
```

---

## 對照表

| 符號  | 宣告時  | 使用時          |
| --- | ---- | ------------ |
| `*` | 指標類型 | 解參考 (取出指向的值) |
| `&` | 引用類型 | 取位址          |


- 野指針
![alt text](image-9.png)

# C++ 指標概念筆記

這份筆記整理了常見的 **髒資料、空指針、`nullptr`、野指針** 等相關概念，並提供解決方法與完整範例。

---

## 0. 聲明與賦值

```cpp
int num = 10;
int* p = &num; // p 指向 num 的位址

int num2;     // 宣告但未初始化，內容可能是髒資料
int* p2;      // 宣告指標，未初始化
p2 = &num2;   // p2 指向 num2 的位址

// ⚠️ 此時 *p2 讀到的內容未定義（髒資料）
num2 = 20;    // 賦值後才有明確值
std::cout << *p2; // ✅ 輸出 20
```

---

## 1. 髒資料（Garbage Data）

* **定義**：未初始化的變數或記憶體內容，值不可預測。
* **來源**：

  * 區域變數未初始化。
  * 動態配置的記憶體未設初值。
* **危險性**：使用髒資料可能導致邏輯錯誤或難以追蹤的 Bug。

```cpp
int x;           // 區域變數，未初始化 → 內容未定義
int* p = new int; // 動態配置，但內容未定義
```

✅ **解決方法**：

* 初始化變數：`int x{};`
* 初始化指標內容：`int* p = new int(0);`

---

## 2. 空指針（Null Pointer）

* **定義**：不指向任何有效記憶體的指標。
* **寫法**：

  * 舊：`int* p = NULL;`
  * 新（C++11 起）：`int* p = nullptr;`
* **危險性**：對空指針解參考會崩潰。

```cpp
int* p = nullptr;
*p = 10; // ❌ 錯誤：解參考空指針
```

✅ **解決方法**：

* 使用前檢查：`if (p != nullptr) { ... }`

---

## 3. `nullptr` 的用途

* **作用**：安全地表示「目前沒有目標」。
* **優點**：區分空指針與野指針，便於檢查。

```cpp
int num = 10;
int* p = nullptr;

if (p == nullptr) {
    p = &num; // 重新指向有效物件
}
```

---

## 4. 野指針（Dangling Pointer）

* **定義**：指向無效記憶體的指標。
* **常見來源與解決方法**：

### 4.1 釋放後未清理

```cpp
int* p = new int(5);
delete p;   // 釋放
*p = 20;    // ❌ 錯誤：p 仍指向已釋放空間
```

**呼叫方式與解決方案：**

```cpp
int main() {
    int* p = new int(5);
    delete p;
    p = nullptr; // ✅ 釋放後設為 nullptr，避免誤用
    if (p == nullptr) {
        std::cout << "p is null" << std::endl;
    }
}
```

---

### 4.2 越界存取

```cpp
int v[4];
int* p = &v[100]; // ❌ 錯誤：超出陣列範圍
```

**呼叫方式與解決方案：**

```cpp
int main() {
    int v[4] = {1, 2, 3, 4};
    for (int i = 0; i < 4; i++) {
        std::cout << v[i] << std::endl; // ✅ 僅在合法範圍內存取
    }
}
```

---

### 4.3 回傳區域變數位址

```cpp
int* foo() {
    int x = 42;
    return &x; // ❌ 錯誤：x 離開作用域就消失
}
```

**錯誤呼叫：**

```cpp
int main() {
    int* p = foo();
    std::cout << *p; // ❌ 未定義行為，UB
}
```

**解決方案 1（回傳值）：**

```cpp
int foo() {
    int x = 42;
    return x; // ✅ 回傳數值
}

int main() {
    int val = foo();
    std::cout << val << std::endl; // 輸出 42
}
```

**解決方案 2（動態配置）：**

```cpp
int* foo() {
    return new int(42); // ✅ 呼叫者負責 delete
}

int main() {
    int* p = foo();
    std::cout << *p << std::endl; // 輸出 42
    delete p; // ✅ 記得釋放
}
```

**解決方案 3（使用 static）：**

```cpp
int* foo() {
    static int x = 42;
    return &x; // ✅ 存活至程式結束
}

int main() {
    int* p = foo();
    std::cout << *p << std::endl; // 輸出 42
}
```

---

### 4.4 區域作用域結束

```cpp
int* p;
{
    int x = 11111;
    p = &x; // ❌ x 在區塊結束後消失
}
cout << *p << endl; // ❌ 看似沒問題，但stack資料隨時可能被清掉 UB
*p = 20;
cout << *p << endl; // 同上, UB
```

**呼叫方式與解決方案：**

```cpp
int main() {
    int* p;
    {
        int x = 10;
        p = &x;
        std::cout << *p << std::endl; // ✅ 在作用域內存取
    }

    // 區塊結束後不要再用 p
    // 解決：複製需要的值
    int safeCopy;
    {
        int x = 10;
        safeCopy = x; // ✅ 把值帶出來
    }
    p = &safeCopy;
    std::cout << *p << std::endl;
}
```

---

## 5. 概念整理

| 概念            | 定義      | 範例                       | 危險性    | 解決方法                            |
| ------------- | ------- | ------------------------ | ------ | ------------------------------- |
| **髒資料**       | 未初始化內容  | `int x; std::cout << x;` | 值不可預測  | 初始化變數、new 時設初值                  |
| **空指針**       | 不指向任何位址 | `int* p = nullptr;`      | 解參考會崩潰 | 使用前檢查 nullptr                   |
| **野指針**       | 指向無效位址  | `int* p; {int x; p=&x;}` | 未定義行為  | delete 後設 nullptr、避免回傳區域變數、檢查邊界 |
| **`nullptr`** | 表示無目標   | `if (p == nullptr)`      | 無危險    | 安全檢查條件                          |

---

## 6. 安全建議

1. 宣告指標時，初始化為 `nullptr`。
2. 釋放後立刻設回 `nullptr`。
3. 避免回傳區域變數的位址。
4. 檢查陣列邊界，避免越界。
5. 使用智慧指標取代裸指標，降低管理負擔。
