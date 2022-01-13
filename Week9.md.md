# Ngrok & WebSocket

[快速讓外網連接本機的利器 — ngrok](https://medium.com/%E4%BC%81%E9%B5%9D%E4%B9%9F%E6%87%82%E7%A8%8B%E5%BC%8F%E8%A8%AD%E8%A8%88/%E5%BF%AB%E9%80%9F%E8%AE%93%E5%A4%96%E7%B6%B2%E9%80%A3%E6%8E%A5%E6%9C%AC%E6%A9%9F%E7%9A%84%E5%88%A9%E5%99%A8-ngrok-ac92f792e1f0)

[使用 ngrok 讓外網連接你的 API](https://ithelp.ithome.com.tw/articles/10197345)

* Ngrok : 一個轉發的伺服器，產生一串公開的網址來讓外網存取你本機上的Port。

***

[WebSocket 基本介紹及使用筆記](https://www.letswrite.tw/websocket/)

* WebSocket

```js
// 前端連結 WebSocket
var ws = new WebSocket(url, [protocol]);

// 監聽 WebSocket 事件
ws.addEventListener('open', function() {
  console.log('連結建立成功。')
})

// Client 端發訊息給 WS Server _ Send (前端)
setTimeout(function() {
  var testMsg = {name: "August", blog: "Let's Write"};
  ws.send(JSON.stringify(testMsg))
}, 10000)

// WS Server端接收Client 端的訊息 _ On (後端)
wss.on('connection', function connection(ws) {
  ws.on('message', function incoming(message) {
    console.log(JSON.parse(message));
  });
});
```

***
延伸閱讀 : [postMessage：主頁、iframe 頁可互相傳值](https://www.letswrite.tw/postmessage/)