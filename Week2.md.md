# Deno ── Crawler & Fileserver & Oak

* Deno的特色:

  * 引入了沙盒的安全設計理念 ── 默認安全，外部程式沒有文件系統、網絡、環境的訪問權限，除非加上各種標籤開啟權限，否則將會因權限不足而被擋住。
  * 支持 TypeScript 的環境。
  * 只分配一個獨立的可執行文件（deno）。
  * 和Node.js之間的一個區別是執行時內建的工具數量，有著自己內建的工具箱，基本上可以直接使用。
  * 有一組經過審計的標準模組，保證能在 Deno 跨平臺的運行。
  * 腳本程式可以被單獨打包為一個 JavaScript 文件。

***

* Deno架構 : [deno.land](https://deno.land/manual/contributing/architecture)

![Deno架構](https://deno.land/images/schematic_v0.2.png)

***

* Crawler(爬蟲) : [curl 的用法指南](http://www.ruanyifeng.com/blog/2019/09/curl-reference.html)
```
curl https://www.example.com   // 爬蟲指令->發出GET請求
```

* Fileserver :
```
reqServer.js
JSON.stringify(Object.fromEntries(ctx.request.headers))  //物件變成字串&把東西變回物件

```

* Oak :
```js
const app = new Application()

app.use((ctx) => {
  ctx.response.body = "Hello World!"
})
___________________________________________________

const app = new Application()

app.use(function(ctx)  {
  ctx.response.body = "Hello World!"
})
___________________________________________________

const app = new Application()  //app:物件

function hello(ctx){
  ctx.response.body = "Hello World!"
}

app.use(hello)  //app.use(回應函數)

// 這三種寫法皆可跑出相同結果

```
await可以參考 : [同步與非同步的一切](https://medium.com/itsems-frontend/javascript-callback-function-993abc2c0b42)
```
await app.listen({ port: 8000 });  //這行才是真正連到伺服器
```
oakInfo : [Deno 几种常用的传参方式](https://zhuanlan.zhihu.com/p/147776578)

```js
console.log('cwd=', Deno.cwd())  //Deno.cwd():取得目前的資料夾
```