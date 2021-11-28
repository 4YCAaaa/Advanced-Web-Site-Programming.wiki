# JavaScript的閱讀筆記
---

### 一些JavaScript的暖身與複習

* JavaScript 是一種物件導向程式語言 (object oriented programming language)。具有 :
    1. 動態 (dynamically typed)
    2. 弱型別 (weakly typed)
    3. 基於原型 (prototype based)

* 有區分大小寫 (case sensitive)，習慣的變數命名風格為駝峰式命名 (camel case)。

* JavaScript 變數本身無須宣告型別，型別的資訊只在值或物件本身，這和強型別語言不同。
    * 以 C 語言來說，在設定變數的時候須給予一個型別，告訴電腦這個變數的型別是int、float、double ...etc.
    * 而 JavaScript 用 var 這個關鍵字來宣告和建立一個變數

```
// 以 C 語言舉例
int a = 100 ;
float b = 34.2 ;

// JavaScript
var food1 = 'cookie',
    food2 = 'fruit',
    food3 = 'candy';
    
var cookie1, cookie2;
```

* 資料型態主要可以分為 1. 基本型別 (primitives) 與 2. 複合資料型態 (composite data types) 
1. 基本型別又分成string、number、boolean(只包含兩種值true與false)、null(變數內沒有東西)、undefined(值還沒有定義/還未指定)
1. 複合資料型態有:
   * 陣列 (Array) : 陣列用來儲存多個資料，陣列中的資料數量，就是這個陣列的長度 (length)
   * 物件 (Object) : 其餘皆可歸類置物件型別
       * 物件的屬性可以透過 . 和 [ ] 來進行存取
* **可以使用undefined、in 運算子、hasOwnProperty()來檢查物件的屬性是否存在，但是hasOwnProperty() 方法不會往上檢查物件的原型鏈 (prototype chain)，只會檢查物件本  身是否存在這個屬性，而 in 運算子則相反。**

* JavaScript 的流程控制 (Control flow) : 程式未必要由上到下依序執行，條件可以控制當遇到某個狀況時，要怎麼執行不同的程式邏輯。
   1. if...else
   1. switch
   1. for
   1. while
   1. label
   1. try catch finally

```
// if & if...else

if (condition) {
  // statements
}

-----------------------------------

// else if

if (condition_1) {
    statement_1;
} else if (condition_2) {
    statement_2;
} else if (condition_n) {
    statement_n;
} else {
    statement_last;
} 

-----------------------------------

// switch

switch (expression) {
  case value_1:
    statements_1
    [break;]
  case value_2:
    statements_2
    [break;]
    ...
  default:
    statements_def
    [break;]
}

-----------------------------------

// for

for (initialExpression; condition; incrementExpression) {
  // statements
}

-----------------------------------

// while

while (condition) {
  // statements
}

// do...while 確保迴圈至少被執行一次 (第一次)
do {
  // statements
} while (condition);

-----------------------------------

// label 用來標記一個迴圈，可搭配 break 和 continue 一起使用，可以用來直接跳出外層的迴圈

label:
statement
break [label];
continue [label];

-----------------------------------

// JavaScript try catch

try {

   // 預期可能會發生錯誤的程式碼

} catch (e) {

   // try 區塊有拋出錯誤時，則執行這裡的程式碼

} finally {

   // finally 區塊的程式碼一定會在最後被執行
   // 你可以省略 finally 區塊

}

```

* 三元運算子: (條件式) ? A : B

* 函數宣告 (Function declaration)
先來看看函數的宣告語法：

```
function functionName(parameter1, parameter2, ...)   // () 中指定這個函數的參數，可以用逗點分隔。
{
    // statements

    // return value;
}
```

* 主要宣告方式有三種，分別是 const 、 let 、 var :
  * const 通常用於宣告永恆不變的數值（識別值），e.g. PI=3.14... 有不可改變的特性。
  * var 宣告一個變數，同時可以非強制性地賦予一初始值或是重複的進行賦值，使用 function 作為界線。
  * let 用於宣告一個「只作用在當前區塊的變數」，初始值可選擇性的設定&可以讓我們對其宣告的變數重新賦值，以 block 作為其作用區。

* console : 印出 
* log : 紀錄
* readTextFileSync:Sync效率較差，盡可能不要使用
* await Deno.readTextFile:可以不使用Sync，但前面要加上await

* 物件導向:把東西裝起來，有點像表格屬性大家共用，然後以屬性做模板，各自做增減內容
```JS  //程式區碼加上JS，程式會出現顏色
class Person {
  constructor(name, age) {
    this.name = name
    this.age = age
    this.friends = ['snoopy', 'garfield']
  }
}

var p1 = new Person('ccc', 52)
console.log(p1)
console.log(JSON.stringify(p1))
```
![](https://i.imgur.com/BqcUZK5.png)

***

參考閱讀:

[重新認識 JavaScript 系列](https://ithelp.ithome.com.tw/users/20065504/ironman/1259)

[JavaScript 語言](https://www.fooish.com/javascript/)