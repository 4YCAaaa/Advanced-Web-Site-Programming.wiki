# Regular Expression

* 正規表達式 (Regular Expression) : 用來比對字串是否符合指定格式的表示式。

```js
// var r = /\d+/g
// var r = /\d+/    // \d 代表所有的數字([0-9])
var r = /[0-9]+/g  //群域
var text = `name:ccc age:52 tel:313534`
var m = text.match(r)
console.log('m=', m)
```

(.*) 可以表達任何字串(.是指所有字元 *是指多個)

/w 比對變數名稱(數字字母底線)

. --> 所有字元

\+ --> 比對一次以上

\* --> 比對零次以上

? --> 比對零次和一次

延伸參考資料:

[十五分鐘認識正規表達式](https://5xruby.tw/posts/15min-regular-expression)

[正規表達式Regular Expression](https://ithelp.ithome.com.tw/articles/10217795?sc=rss.iron)

[正则表达式 - 教程](https://www.runoob.com/regexp/regexp-tutorial.html)


***

```js

export function layout(title, content)  //把CSS模板固定下來

---

//注意要使用的地方

.get('/post/new', add)  //參數會放在網址(網址會變很長一串)

.post('/post', create);  //參數會放在內文(body)中傳遞

```
