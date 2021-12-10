# Crawler

[網路爬蟲淺談](https://medium.com/@bindaguo/%E7%B6%B2%E8%B7%AF%E7%88%AC%E8%9F%B2%E6%B7%BA%E8%AB%87-afcae0694f13)

[認識網路爬蟲](https://pala.tw/what-is-web-crawler/)

* 搜尋引擎 = 爬蟲 + 全文檢索
* 爬蟲可以用來攻擊 : Denial-of-service attack  <-->  可以對付爬蟲 : 產生假網址，一直讓爬蟲爬到假網址
* 可以用來測試自動化 : end-to-end test ( 使用 puppeteery做測試 )

* 爬蟲抓網址 : 

```js

let url = Deno.args[0]
console.log('fetch page at : ', url)
const res = await fetch(url);
const data = await res.text();
console.log(data)

```

* 爬蟲會一直爬，只要有超連結就會把超連結丟到urlList中(只偵測絕對路徑)

```js
async function getPage(url) {
  const res = await fetch(url);
  return await res.text();
}

function html2urls(html) {
  var r = /\shref\s*=\s*['"](.*)['"]/g
  var urls = []
  while (true) {
    let m = r.exec(html)
    if (m == null) break
    urls.push(m[1])
  }
  return urls
}

async function craw(urlList) {      // 增加urllist的空間
  for (let i=0; i<urlList.length; i++) {
    var url = urlList[i]
    console.log(url, 'download')
    if (!url.startsWith('http')) continue
    try {
      var page = await getPage(url)
      await Deno.writeTextFile(`data/${i}.txt`, page)
      var urls = html2urls(page)
      for (url of urls) {
        urlList.push(url)
      } 
    } catch (error) {
      console.log('error=', error)
    }
  }
}

var urlList = [
  'https://example.com', 
]

await craw(urlList)

```