# 雜項 : 伺服器與流量 & 反向代理 & 網頁快取 & 微服物 & 容器化

[如何評估網站流量需要租什麼樣規格的伺服器](https://blog.aidec.tw/post/server-needed-for-your-website)
* 伺服器評估方式 : 
1. 需要多少記憶體 ? 
1. 需要多少頻寬 ? 
1. 需要多少流量 ? 
1. 需要多少併發量 ?
1. 需要多少CPU ?
1. 同時在線人數估算 ? 

***

[反向代理](https://zh.wikipedia.org/wiki/%E5%8F%8D%E5%90%91%E4%BB%A3%E7%90%86)

[透過用戶代理偵測瀏覽器](https://developer.mozilla.org/zh-TW/docs/Web/HTTP/Browser_detection_using_the_user_agent)

* 反向代理 : 伺服器根據客戶端的請求，從關聯的後端伺服器取得資源，再將資源返回，客戶端只會得知反向代理的IP位址。

  * 使用反向代理的好處:

    1. 客戶端隱藏伺服器（叢集）的IP位址
    1. 安全:對DoS的防護
    1. 負載均衡
    1. 靜態內容及短時間內有大量存取請求的動態內容提供快取服務
    1. 私有網路下（如區域網路）的伺服器叢集提供NAT穿透及外網發布服務
    1. 提供HTTP存取認證

***

[如何使用Redis做MySQL的缓存](https://database.51cto.com/art/201809/583238.htm)

[[不是工程師] 讓網站速度飛快的秘密，你了解什麼是網頁快取(Cache)嗎?](https://progressbar.tw/posts/93)

* 網頁快取(Cache) : 降低使用者端的 Request 發送 & 減少 Server Response 回去使用者端資料所造成的遲緩和浪費。
* Json : 不用一開始就定義的檔案結構，不適合放進關聯式資料庫。

***

[微服物概述](https://www.twblogs.net/a/5d8cc338bd9eee5327002fc2)

* 微服物 : 為架構風格，是一種將單一應用程序開發爲一組小型服務的方法，每一個單個微服物，具備一個單體應用的所有特性，就是一個單獨的單體應用。

***

* 容器化 : 可讓不同的應用程式在共用 OS 上彼此隔離。

***

網頁安全 : 

* SHA256 Hash : 雜湊算法，用在資料加密


***

