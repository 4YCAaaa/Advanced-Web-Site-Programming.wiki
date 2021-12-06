# 前端 & Template & Session

[什麼是前後端分離？](https://ithelp.ithome.com.tw/articles/10231011)

[前端渲染HTML與後端渲染HTML的區別](https://iter01.com/474025.html)

* 前端 : 將資料呈現給使用者、搜集使用者資料的部分

  * Web1.0 : 一直換頁
  * Web2.0 : 使用書籤做頁面的轉換，講求互動性 ( 例如 : Canvas功能 ) ，前端和後端被切開 ( 前端為 json 檔網址處理、後端傳送 json 檔案 )

* 後端 : 儲存、處理資料和實作服務功能的部分

[AJAX介紹](https://www.w3schools.com/js/js_ajax_intro.asp)

* AJAX : 把 # 作為傳遞切換路徑的方式，無需重新加載頁面即可更新網頁。

***

[在 Node.js 中使用 EJS 作為模板引擎](https://www.geeksforgeeks.org/use-ejs-as-template-engine-in-node-js/)

* Template : 

  * 使用不同的模板引擎，所使用的 if for 之類的語法也不一樣，有助於用最少的代碼創建 HTML 模板。

  * EJS : 是 Node.js 使用的模板引擎。

  * Djs : 是deno檔案的模板引擎。

語言本身不太有安全性問題，安全性問題通常是設計者的設計有誤或被鑽漏洞。

***

* Session : 做登入登出的功能 不同瀏覽器有不同的session，可以讓不同用戶做使用。

```
ctx.state.session.set('user', user)  //  設定資料傳給session
await ctx.state.session.get('user')  //  從伺服器上取資料需要 await
```

* 條件 (三元) 運算子 是 JavaScript 唯一用到三個運算元的運算子 ： 這個運算子常常被用來當作 if 的簡潔寫法。

```
condition ? exprIfTrue : exprIfFalse      //  條件 ? 條件是 truthy : 條件是 falsy
```


* 一般進去網址超連結 : get

* 表單回傳用 : post