# C++ 陣列、指標與記憶體分配（入門整理）

這份筆記幫助初學者理解 **一維/二維陣列**、**stack vs heap**、**指標陣列** 等概念。重點是由淺入深、一步一步拆開來看。

---

## 1. 陣列與記憶體位置

在 C++ 中，陣列可以建立在兩個地方：

* **Stack（棧）**：

  * 例如 `int arr[3];`
  * 大小必須在編譯時確定。
  * 自動釋放，函式結束後記憶體回收。
  * 記憶體 **連續**。

* **Heap（堆）**：

  * 例如 `int* arr = new int[3];`
  * 大小可以在程式執行時決定。
  * 需要手動 `delete[] arr;` 釋放。
  * 記憶體 **連續**。

---

## 2. 一維陣列與指標

```cpp
int arr[3] = {1, 2, 3};   // 在 stack 上
int* p = arr;             // p 指向 arr[0]

cout << arr[0] << endl;   // 1
cout << p[0] << endl;     // 1
cout << *p << endl;       // 1
```

### 規則：

* 陣列名稱 `arr` 在大部分情況下會退化成「指向第一個元素的指標」。
* `p[i]` 等價於 `*(p + i)`。
* 所以 `p[0]` 就是物件本身，不需要再 `*p[0]`。

---

## 3. 二維陣列

### Stack 上的二維陣列

```cpp
int arr[2][3];  // 2 列 3 行，記憶體連續
arr[0][0] = 1;
arr[1][2] = 6;
```

* 存取方式：`arr[i][j]`
* 完全連續記憶體。

### Heap 上的二維陣列（兩種方式）

#### (a) 指標陣列（每列分開配置，不連續）

```cpp
int rows = 2, cols = 3;
int** arr = new int*[rows];
for (int i = 0; i < rows; i++) {
    arr[i] = new int[cols];
}

arr[0][0] = 1;
arr[1][2] = 6;

for (int i = 0; i < rows; i++) delete[] arr[i];
delete[] arr;
```

👉 `arr` 是一個「指標陣列」，每個 `arr[i]` 指向一列。語法跟 stack 上的一樣 (`arr[i][j]`)，但記憶體 **不連續**。

#### (b) 一次性分配（連續）

```cpp
int* arr = new int[rows * cols];

arr[0 * cols + 0] = 1;   // arr[0][0]
arr[1 * cols + 2] = 6;   // arr[1][2]

delete[] arr;
```

👉 記憶體 **連續**，但要自己算索引 `i * cols + j`，不再能直接寫 `arr[i][j]`。

---

## 4. 二維陣列中的指標運算

以 `Student** arr` 為例：

```cpp
arr[0]      // 型別：Student*  → 指向第 0 列
arr[0][0]   // 型別：Student   → 第 0 列的第 0 個 Student
*arr[0]     // 型別：Student   → 等價於 arr[0][0]
arr[0]->name      // 等價於 arr[0][0].name
(*arr[0]).name    // 也等價於 arr[0][0].name
```

📌 規則：

* `[]` 的優先級比 `*` 高，所以 `*arr[0] = *(arr[0])`。
* `arr[i][j]` 展開就是 `*(*(arr + i) + j)`。
* 只要最後結果是「物件」，就用 `.`；如果是「指標」，就用 `->` 或 `*`。

---

## 5. Student 範例

### Heap 建立 2x3 Student 陣列（指標陣列方式）

```cpp
struct Student {
    std::string name;
};

int rows = 2, cols = 3;
Student** arr = new Student*[rows];
for (int i = 0; i < rows; i++) {
    arr[i] = new Student[cols];
}

arr[0][0].name = "周杰伦";
arr[1][2].name = "王力宏";

cout << arr[0][0].name << endl;  // 周杰伦
cout << arr[0]->name << endl;    // 也是周杰伦
```

👉 `arr[0][0]` 是 Student 物件，直接 `.name` 就可以了，不用再 `*`。
👉 `arr[0]->name` 等價於 `arr[0][0].name`。

---

## 6. Stack vs Heap 的差別

| 位置               | 宣告方式                             | 是否連續  | 大小決定時間 | 釋放方式      |
| ---------------- | -------------------------------- | ----- | ------ | --------- |
| **Stack**        | `int arr[2][3];`                 | ✅ 連續  | 編譯期固定  | 自動釋放      |
| **Heap (指標陣列)**  | `int** arr = new int*[rows];`    | ❌ 不連續 | 執行期決定  | 手動 delete |
| **Heap (一次性分配)** | `int* arr = new int[rows*cols];` | ✅ 連續  | 執行期決定  | 手動 delete |

---

## ✅ 結論

* Stack 陣列簡單快速，但大小固定。
* Heap 陣列可以動態調整大小：

  * **指標陣列**：存取直觀 (`arr[i][j]`)，但不連續。
  * **一次性分配**：記憶體連續（快取友善），但要自己算索引。
* `arr[i][j]` 展開後本質就是 `*(*(arr+i)+j)`。
* 只要最後取得的是物件本身，用 `.`；如果是指標，就用 `->` 或 `*`。
