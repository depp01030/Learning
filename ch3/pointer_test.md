# C++ 指標、參考、const 入門範例整理

這份筆記整理了常見的指標、參考、const 與傳值/傳址的範例，方便快速理解與對照。

---

## Q1 值 vs 位址 vs 解參考

```cpp
int x = 10;
int* p = &x;
cout << x << " | " << p << " | " << *p << endl;
```

**輸出**：`10 | 0x7ffee... | 10`

* `x`：值
* `p`：位址（每次可能不同）
* `*p`：解參考後的值

---

## Q2 指標解參考改值

```cpp
int x = 5;
int* p = &x;
*p = 7;
cout << x << endl; // 7
```

---

## Q4 傳值（不會改外面）

```cpp
void f(int v) { v = 20; }
int x = 10;
f(x);
cout << x << endl; // 10
```

---

## Q5 傳指標（改到外面）

```cpp
void f(int* p) { *p = 20; }
int x = 10;
f(&x);
cout << x << endl; // 20
```

---

## Q6 傳參考（改到外面）

```cpp
void f(int& r) { r = 20; }
int x = 10;
f(x);
cout << x << endl; // 20
```

---

## Q7 傳指標但只改「指標的副本」

```cpp
void f(int* p) {
    int y = 99;
    p = &y; // 只改形參副本，y 消失後指向無效
}
int x = 10;
int* px = &x;
f(px);
cout << *px << endl; // 10
```

---

## Q8 想改「呼叫端指標本身」→ 用「指標的參考」

```cpp
void f(int*& p) { p = new int(42); }
int* p = nullptr;
f(p);
cout << *p << endl; // 42
delete p;
```

---

## Q9 struct 傳值（不改外面）

```cpp
struct S { int n; };
void f(S s) { s.n = 7; }
S a{3};
f(a);
cout << a.n << endl; // 3
```

---

## Q10 struct 指標傳入（改內容）

```cpp
struct S { int n; };
void f(S* ps) { ps->n = 7; }
S a{3};
f(&a);
cout << a.n << endl; // 7
```

---

## Q11 struct 參考傳入（改內容）

```cpp
struct S { string name; };
void setName(S& s) { s.name = "depp"; }
S a{"mavy"};
setName(a);
cout << a.name << endl; // depp
```

---

## Q12 指標參考 + 區域物件生命期

```cpp
struct S { int n; };
void f(S*& ps) {
    S local{123};
    ps = &local; // 指向區域變數
} // local 銷毀
S* p = nullptr;
f(p);
// cout << p->n; // ❌ 未定義行為
cout << (p == nullptr) << endl; // 0（p 非 nullptr，但不可解參考）
```

---

## Const 指標組合

* `const int* p`：指向常量的指標（不能改 \*p，可改指向）
* `int* const p`：常量指標（不能改指向，可改 \*p）
* `const int* const p`：既不能改指向，也不能改值

---

## Q13 const int\*：可換指向，不可改值

```cpp
void foo(const int* p) {
    static int other = 99;
    p = &other; // OK，只改副本
    cout << *p << endl;
}
int x = 10;
foo(&x);
cout << x << endl; // 10
```

**輸出**：`99 10`

---

## Q14 int\* const：不可換指向，可改值

```cpp
void foo(int* const p) {
    *p = 77;   // OK
}
int x = 10;
foo(&x);
cout << x << endl; // 77
```

---

## Q15 const int\* const：既不可換指向，也不可改值

```cpp
void foo(const int* const p) {
    cout << *p << endl;
}
int x = 10;
foo(&x); // 10
```

---

## Q16 嘗試在 const int\* 中改值（錯誤）

```cpp
void foo(const int* p) {
    // *p = 123; // ❌ 編譯錯誤
}
```

---

## Q17 const int&（常量參考）

```cpp
void foo(const int& r) { cout << r << endl; }
int x = 10;
foo(x);     // 綁定左值
foo(123);   // 綁定右值（生命期延長）
```

---

## Q18 const int\* 與 \&num 的對比

```cpp
void show(const int* p) { cout << *p << endl; }
void setv(int& r) { r = 500; }
int num = 30;
show(&num);  // 30
setv(num);   // 改成 500
```

---

## Q19 指標的參考 + const

```cpp
void rebind_const_ptr(const int*& p, const int* new_target) {
    p = new_target; // 改指向，但不能改 *p
}
int a = 10, b = 20;
const int* pc = &a;
rebind_const_ptr(pc, &b);
cout << *pc << endl; // 20
```

---

## Q20 實務建議

```cpp
void set_value(int& x, int v) { x = v; }              // 改值
void reset_ptr(int*& p, int v) { delete p; p = new int(v); } // 改指向
```

* 只想改值 → 用 `int&`
* 想改呼叫端指標 → 用 `int*&` 或 `int**`
* 小心生命期，不要指向區域變數
* 有 `new` 就要 `delete`，建議用 `std::unique_ptr`

---

## 📌 總結速記

* `const int* p`：不能改 \*p，可改指向
* `int* const p`：可改 \*p，不能改指向
* `const int* const p`：都不能改
* 傳 `&num` 給吃 `int*` 的函式 → OK（產生臨時指標）
* 想改呼叫端指標本身 → 用 `int*&` 或 `int**`
* 只想改值 → 用 `int&`
* 注意區域變數生命期
* 有 `new` 就要 `delete`（或用智慧指標）
