# 數組特點 
![alt text](image-1.png)
![alt text](image-2.png)
![alt text](image-3.png)
![alt text](image-4.png)
```
int v[] = {1,2,3,4,5}
cout << v << endl; // 會直接輸出記憶體位置（有點像指針
```
# C++ 陣列宣告與初始化規則

## 基本觀念

* **編譯期常數 (compile-time constant)**：編譯器在編譯時就能確定的數值，例如 `const int cn = 10;` 或 `constexpr int n = 10;`。
* **執行期變數 (runtime variable)**：程式執行時才能決定的數值，例如 `int n = 10;`。

在 C++ 標準中，陣列大小必須是編譯期常數，否則編譯器無法在 **stack** 上正確配置空間。部分編譯器（如 GCC/Clang）提供 **VLA (Variable Length Array)** 作為擴充功能，但這不是標準 C++。

---

## 範例

```cpp
int n = 10;        // runtime 變數
const int cn = 10; // compile-time 常數

int arr[n];             // ⚠️ 可以 (VLA，非標準 C++)
int arr_[n] = {1,2,3};  // ❌ 不行，初始化需要編譯期大小
int arr2[cn] = {1,2,3}; // ✅ 可以，cn 是編譯期常數
int* p_arr = new int[n](); // ✅ 可以，new 在 heap 配置
```

---

## 為什麼？

### 1. `int arr[n];`

* 在 **標準 C++** 中不合法，因為 `n` 是執行期變數。
* GCC/Clang 支援 **VLA**，會在 stack runtime 配置空間。
* 👉 非標準 C++ 行為。

### 2. `int arr_[n] = {1,2,3};`

* 陣列初始化需要編譯期確定大小，才能檢查初始化列表並補零。
* `n` 是 runtime 變數，編譯器無法檢查 → 報錯。

### 3. `int arr2[cn] = {1,2,3};`

* `cn` 是編譯期常數，編譯器能確定大小。
* 初始化合法 → 剩下的元素自動補 0。

### 4. `int* p_arr = new int[n]();`

* `new` 在 **heap** 動態配置，大小本來就是 runtime 決定。
* 初始化列表或 `()` 在 runtime 執行，不需要編譯期檢查。
* 👉 合法。

---

## 總結規則

* **宣告但不初始化**

  * 標準 C++：大小必須是編譯期常數。
  * 非標準 C++（如 GCC VLA）：允許 runtime 變數大小。

* **宣告並初始化**

  * 大小必須是編譯期常數，否則不合法。

* **動態配置 (new)**

  * 大小在 runtime 決定，本來就合法。


# 字符數組
![alt text](image-5.png)
![alt text](image-6.png)