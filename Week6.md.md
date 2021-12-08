# 前端 & Template & Session

[什麼是前後端分離？](https://ithelp.ithome.com.tw/articles/10231011)

[前端渲染HTML與後端渲染HTML的區別](https://iter01.com/474025.html)

* 前端 : 將資料呈現給使用者、搜集使用者資料的部分

  * Web1.0 : 一直換頁
  * Web2.0 : 使用書籤做頁面的轉換，講求互動性 ( 例如 : Canvas功能 ) ，前端和後端被切開 ( 前端為 json 檔網址處理、後端傳送 json 檔案 )，互動性比較流暢，程式碼大部分都在前端比較多，對伺服器的壓力比較小。

* 後端 : 儲存、處理資料和實作服務功能的部分

***

[AJAX介紹](https://www.w3schools.com/js/js_ajax_intro.asp)

[使用 puppeteer 測試你的 AJAX 程式](https://gitlab.com/ccc110/sa/-/tree/master/se/08-verify/02-ajax/02-blogAjax)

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
如果記在全域變數，會所有人一起增減(針對所有)，針對一個人的話要針對瀏覽器。

```
import { Session } from "https://deno.land/x/oak_sessions/mod.ts";  //  引用
const session = new Session();  //  使用
ctx.state.session.set('user', user)  //  設定資料傳給session
await ctx.state.session.get('user')  //  從伺服器上取資料需要 await
```

* 條件 (三元) 運算子是 JavaScript 唯一用到三個運算元的運算子 ： 這個運算子常常被用來當作 if 的簡潔寫法。

```
condition ? exprIfTrue : exprIfFalse      //  條件 ? 條件是 truthy : 條件是 falsy
```


* 一般進去網址超連結 : get
* 表單回傳用 : post

***

[Koa-session](https://hsiangfeng.github.io/nodejs/20190713/2568786340/)


```js
const session = require('koa-session');

app.keys = ['some secret hurr'];   //  這行是要生成 cookie 時使用的，也就是下方其中一個選項 signed 所需要

const CONFIG = {
  key: 'koa:sess', /** cookie 金鑰 (string) (預設: koa:sess) */
  /** (number || 'session') maxAge 是以毫秒為單位(1000 = 1 秒) (預設: 1 天) */
  /** 'session' 的相關設置將會影響到關閉瀏覽器清除 cookie or session */
  /** 注意: session cookie 若被竊取, 將會導致永不過期的問題 */
  maxAge: 86400000,
  autoCommit: true, /** (boolean) 自動提交 header 資訊 (預設: true) */
  overwrite: true, /** (boolean) 可覆蓋若不覆蓋 (看不懂意思) (預設: true) */ 
  httpOnly: true, /** (boolean) 是否開啟 httpOnly，也就是要不要給 JavaScript 讀取  (預設: true) */
  signed: true, /** (boolean) 是否附上簽名 (看不懂意思) (預設: true) */
  rolling: false, /** (boolean) Force a session identifier cookie to be set on every response. The expiration is reset to the original maxAge, resetting the expiration countdown. (看不懂意思) (預設: is false) */
  renew: true, /** (boolean) 是否 session 即將到期時自動更新，也就是瀏覽器重新整理後會自動給予新的 session (建議給 true) (預設: is false)*/
};

app.use(session(CONFIG, app));
```

* 使用者登入&登出

```js
async function login(ctx){
    ctx.state.session.set('user', user)         //   設置登入使用者
    var user = await ctx.state.session.get('user')      // 取得數據(***需要加上await)
    console.log(user.username)
}

async function logout(ctx) {
   ctx.state.session.set('user', null)      // 在登出時，清空使用者(null)
}
```