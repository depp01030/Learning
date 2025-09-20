# Struct

```cpp
struct Student {
    string name,
    int id,
    string gender = "男性";
}
struct Student stu = {"depp", 3 }  // struct 可省（建議不省） ; 可以有預設值
cout << stu.gender << endl;

struct Strudent stu_arr[3]; // array of students.

// 申請heap
struct Student *p_stu = new Student {"depp", 4, "male"};
```
- 預設 public
- 習慣上，用來建構純資料結構

- Struct v.s Class
    - struct 和 class 都能有建構子、解構子、繼承、多型。
    - 都能有 public / protected / private 成員。
    - 都能定義成員函式、虛函式。

