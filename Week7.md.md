# Cookie & Middleware & Fetch

[HTTP Cookies 和 Session 使用](https://medium.com/%E9%BA%A5%E5%85%8B%E7%9A%84%E5%8D%8A%E8%B7%AF%E5%87%BA%E5%AE%B6%E7%AD%86%E8%A8%98/%E7%AD%86%E8%A8%98-http-cookie-%E5%92%8C-session-%E4%BD%BF%E7%94%A8-19bc740e49b5)

[[不是工程師] 會員系統用Session還是Cookie? 你知道其實他們常常混在一起嗎？](https://progressbar.tw/posts/92)

[Session與Cookie差別](https://medium.com/tsungs-blog/day14-session%E8%88%87cookie%E5%B7%AE%E5%88%A5-eb7b4035a382)

* Session & Cookie

Cookie : 屬於一種小型的文字檔案，透過加密的方式儲存在用戶端（Client Side）上的資料，瀏覽器保存以便之後相同的伺服器發送請求時附上。

Session : 創建一個相對應且獨特的 ID（Session ID），在回傳的 Cookie 中附上。

***

[MVC網站框架(六)Middleware中介軟體](https://ithelp.ithome.com.tw/articles/10187532)

[何謂 Middleware？如何幫助我們建立 Express 的應用程式](https://medium.com/pierceshih/%E7%AD%86%E8%A8%98-%E4%BD%95%E8%AC%82-middleware-%E5%A6%82%E4%BD%95%E5%B9%AB%E5%8A%A9%E6%88%91%E5%80%91%E5%BB%BA%E7%AB%8B-express-%E7%9A%84%E6%87%89%E7%94%A8%E7%A8%8B%E5%BC%8F-19082b1d8e06)

[Backend - Express](https://ithelp.ithome.com.tw/articles/10185192)

* Middleware ( 中介軟體 ) : 可以接收 request 和 response 物件的一個函式。

```js

await next()   // 輪流讓middleWare執行

```

***

[Fetch練習(GET和POST請求)](https://ithelp.ithome.com.tw/articles/10252941)

* Fetch : 送出請求。當請求成功，fetch就會回傳一個promise物件 ( state : fulfilled ) ，會放有我們想抓資料的response物件。

語法:

```js

let promise = fetch(url, [options])  // url是要訪問的網址/options是一堆可選的参數，語法結構與Promise非常相似，同樣是用then和catch方法來處理成功和失敗的結果。

```

fetch傳回帶有Response物件的Promise物件 : 

```js
fetch('https://randomuser.me/api/')
    .then((response) => {
        console.log(response); 
    })
    .catch((error) => {
        console.log(`Error: ${error}`);
    })

```

Response物件中抽取我們想抓的資料 : 

```js

fetch('https://randomuser.me/api/')
    .then((response) => {
        return response.json();
    })
    .then( (response) => {
        console.log(response);
    })
    .catch((error) => {
        console.log(`Error: ${error}`);
    })

```