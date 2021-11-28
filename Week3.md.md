# Deno ── TypeScript & Router & Chain syntax

* TypeScript : JavaScript加上型態

    延伸參考資料 : [遠征 TypeScript・行前準備](https://ithelp.ithome.com.tw/articles/10214719)

* Router的method有 : 
  * get 
  * add
  * delet
  * post

* Express Router : [額外的一些路由設定](https://blog.gtwang.org/programming/learn-to-use-the-new-router-in-expressjs-4/)  [分析 Routing](https://ithelp.ithome.com.tw/articles/10207006)

```
// ---- 基本設定 ----
var express = require('express');
var app     = express();
var port    = process.env.PORT || 8080;

// ---- ROUTES ----

// 舊方法
app.get('/sample', function(req, res) {
  res.send('this is a sample!');
});

// Express Router

var router = express.Router();  // 建立 Router 物件

router.get('/', function(req, res) {
  res.send('home page!');
});  // 首頁路由 (http://localhost:8080)

router.get('/about', function(req, res) {
  res.send('about page!');
});  // 另一張網頁路由 (http://localhost:8080/about)

app.use('/', router);  // 將路由套用至應用程式

app.listen(port);  // ---- 啟動伺服器 ----

//將路由套用至應用程式時，可以指定路由的基礎路徑，舉例來說，如果我們將路徑指定為 /ap。
//這樣的特性可以讓我們很方便地將不同功能的路由區分開來，分別建立不同的 Router 物件，以不同的路徑套用至應用程式中，讓程式結構模組化且更有彈性。

```
* Route Middleware : 
 [額外的一些路由設定](https://blog.gtwang.org/programming/learn-to-use-the-new-router-in-expressjs-4/)

Express 的 middleware 功能可以讓請求（request）在被處理之前，可以使用 middleware 來處理。

```
var router = express.Router();  // 建立 Router 物件

// 在每一個請求被處理之前都會執行的 middleware
router.use(function(req, res, next) {

  console.log(req.method, req.url);  // 輸出記錄訊息至終端機

  next();  // 繼續路由處理
});

router.get('/', function(req, res) {
  res.send('home page!');
});  // 首頁路由 (http://localhost:8080)

router.get('/about', function(req, res) {
  res.send('about page!');
});  // 另一張網頁路由 (http://localhost:8080/about)

app.use('/', router);  // 將路由套用至應用程式

//只要有任何請求要處理時，終端機上就會輸出對應的紀錄訊息。
//在使用 middleware 時必須要注意放置位置
```


* 輸出型式 : 如果.JS要轉成.HTML 可以用 deno run ~.js > ~.html

* Chain syntax : [鍊式語法](http://pkuwwt.github.io/d3-tutorial-cn/chaining-methods.html)

