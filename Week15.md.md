# 前端加解密 & Hash & dvm

[MD5訊息摘要演算法](https://zh.wikipedia.org/wiki/MD5)

[Base64](https://zh.wikipedia.org/wiki/Base64)

[RSA加密演算法](https://zh.wikipedia.org/wiki/RSA%E5%8A%A0%E5%AF%86%E6%BC%94%E7%AE%97%E6%B3%95)

* 前端常用的幾種加密方法 : 

  * base64 加密 : 常用於在通常處理文字資料的場合，表示、傳輸、儲存一些二進位資料，包括MIME的電子郵件及XML的一些複雜資料。

  * res 加密 :

    1. RSA加密演算法是一種非對稱加密演算法，在公開金鑰加密和電子商業中被廣泛使用。
    1. 對極大整數做因數分解的難度決定了 RSA 演算法的可靠性。

  * md5 加密 : 

    1. 將資料（如一段文字）運算變為另一固定長度值，是雜湊演算法的基礎原理。但無法防止碰撞攻擊，因此不適用於安全性認證，如SSL公開金鑰認證或是數位簽章等用途。

    1. MD5是輸入不定長度資訊，輸出固定長度128-bits的演算法。經過程式流程，生成四個32位元資料，最後聯合起來成為一個128-bits雜湊。基本方式為，求餘、取餘、調整長度、與連結變數進行迴圈運算。得出結果。

    1. Usage:

```
var md5 = require('md5');
 
console.log(md5('message'));
```


***

[編碼(encoding) vs 加解密 vs 雜湊(Hash)](https://ithelp.ithome.com.tw/articles/10211783?sc=rss.qu)

* 編碼 : 將原本的資料經過一個運算轉換成另一組資料，如果要還原成原本資料解碼。

* 加解密 : 要還原成原始資料我們只能透過一樣的Key才可以達成。

* 雜湊 : 一個不可逆的算法，相同的值用SHA運算過後值都是一樣的。

***

[dvm](https://github.com/justjavac/dvm)

* dvm : Deno 版本管理器，可以方便管理多個活動 deno 版本的方法。





