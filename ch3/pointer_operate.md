![alt text](image-10.png)
![alt text](image-11.png)
# 指針運算

```cpp
int main() {
    int v[] = {1, 2, 3, 4, 5};   // 內存連續排列
    int* vp = v;                 // 指標 vp 紀錄了陣列第 0 個元素的地址
    /* NOTE:
    int* vp1 = v;       // ✅ v 退化成 int*，指向 v[0]
    int* vp2 = &v[0];   // ✅ &v[0] 是 int*，指向第一個元素
    int* vp3 = &v;      // ❌ &v 的型別是 int (*)[5]，不是 int*
    */
    cout << "數組的第一個元素是: " << *vp << endl;
    cout << "數組的第一個元素是: " << v[0] << endl;
    *(vp+1) = 33;
    cout << "數組的第二個元素是: " << *(vp + 1) << endl; // vp+1 等於內存地址+4 bytes，正好是下一個元素
    // >> 33
    cout << "數組的第二個元素是: " << v[1] << endl; 
    // >> 33

    return 0;
}
```

# 動態記憶體分配
- new int[5];
    → 元素未初始化，裡面會是不確定的隨機值（髒資料）。

- new int[5] ();
    → 用 () 初始化，所有元素設為 0。

- new int[5]{1,2,3};
    → 用大括號初始化，前三個元素是 1,2,3，剩下自動補 0。

```cpp
int main() {

    // 動態記憶體分配
    /* 合法做法：
    
    // 元素未初始化，裡面會是不確定的隨機值（髒資料）。
    int *p = new int[5]; 

    // 用 () 初始化，所有元素設為 0。
    int *p = new int[5](); 

    // 用大括號初始化，前三個元素是 1,2,3，剩下自動補 0。
    - new int[5]{1,2,3}; 
    
    */

    int *p;
    int *p_stack;
    {
        int arr[3] = {1,2,3};

        p_stack = arr;                         // ⚠️ 指向區域變數 arr
        p = new int[11]{3,2,1,55};             // ✅ 在 heap 配置合法空間
        cout << p_stack[0] << endl;            // 在作用域內，合法，輸出 1
    } // ← 這裡區塊結束，arr 消失，p_stack 成為野指針

    cout << p[3] <<endl;    // ✅ 安全，輸出 55（因為 p 指向 heap）
    // p_stack 已經變成野指針
    cout << p_stack[0] << endl; // ⚠️ 未定義行為：p_stack 指向的 arr 已經消失

    delete[] p;           // 記得釋放 heap 空間
    return 0;
}
```

# 懸掛指針

``` c++
#include <iostream>
using namespace std;

int main() {
    int* p1 = new int;  // 在 heap 上分配一個 int
    *p1 = 10;           // 賦值

    int* p2 = p1;       // 讓 p2 指向與 p1 相同的記憶體

    cout << "p1 指向的內存區域的值是: " << *p1 << endl;

    delete p1;          // 釋放記憶體

    // 此時 p2 變成野指針，因為它指向已經被釋放的區域
    cout << "p2 指向的內存區域的值是: " << *p2 << endl; // ⚠️ 未定義行為

    return 0;
}

```


# 常量指針
## Understanding `const` with Pointers in C++

In C++, the position of `const` relative to the type and pointer can sometimes be confusing. The key rule is: **`const` applies to whatever is immediately to its left; if nothing is on the left, it applies to whatever is on the right.**

Let's break down the different cases.

---

## 1. Pointer to `const`

```cpp
const int* p;
int const* p;  // equivalent
```

* **Meaning**: `p` is a pointer to a `const int`.
* The value pointed to by `p` cannot be modified through `p`.
* The pointer itself can be reassigned to point somewhere else.

Example:

```cpp
int a = 10, b = 20;
const int* p = &a;  // or int const* p = &a;
//*p = 15;   // ❌ Error: cannot modify value through p
p = &b;      // ✅ Allowed: pointer can point elsewhere
```

---

## 2. `const` pointer (must be initialized)

```cpp
int* const p = &a;
```

* **Meaning**: `p` is a constant pointer to an `int`.
* The address stored in `p` **cannot change** after initialization.
* Since the pointer itself is constant, it **must be initialized at declaration**.
* The value at that address can still be modified.

Example:

```cpp
int a = 10;
int* const p = &a; // ✅ Must initialize here
*p = 15;   // ✅ Allowed: can modify value
//p = &b;  // ❌ Error: cannot change address
```

---

## 3. `const` pointer to `const` (must be initialized)

```cpp
const int* const p = &a;
int const* const p = &a;  // equivalent
```

* **Meaning**: `p` is a constant pointer to a constant int.
* Neither the pointer target nor the value can be changed.
* Since the pointer is constant, it **must be initialized at declaration**.

Example:

```cpp
int a = 10;
const int* const p = &a; // ✅ Must initialize here
//*p = 15;  // ❌ Error: cannot modify value
//p = &b;   // ❌ Error: cannot change address
```

---

## Summary Table

| Declaration          | Equivalent form      | Must initialize? | Can reassign pointer? | Can modify value? |
| -------------------- | -------------------- | ---------------- | --------------------- | ----------------- |
| `const int* p`       | `int const* p`       | ❌ No             | ✅ Yes                 | ❌ No              |
| `int* const p`       | —                    | ✅ Yes            | ❌ No                  | ✅ Yes             |
| `const int* const p` | `int const* const p` | ✅ Yes            | ❌ No                  | ❌ No              |

---

## Key Insight

* `const` placement before or after the type (`const int*` vs `int const*`) makes **no difference**.
* Always read declarations **right-to-left**:

  * `int*` → "pointer to int"
  * `const int*` / `int const*` → "pointer to const int"
  * `int* const` → "const pointer to int" (must initialize)
  * `const int* const` / `int const* const` → "const pointer to const int" (must initialize)
