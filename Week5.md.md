# SQL & linode + pm2

[SQL指令](https://www.1keydata.com/tw/sql/sqlselect.html)

* SQL ( Structured Query Language ) : 是用來管理以及操作資料的語言。

  * 有四大語言 :

     1. 資料查詢語言 ( DQL ) : 定義語言到底是要定義什麼東西
     1. 資料定義語言 ( DDL ) : 操作語言就是要操作你的資料
     1. 資料操縱語言 ( DML ) : 新增好資料後，做查詢的動作
     1. 資料控制語言 ( DCL ) : 可對資料存取權進行控制的指令

[從問題理解與活用SQL語法](https://ithelp.ithome.com.tw/users/20120331/ironman/2817)

* 主鍵 (Primary Key) : 每一筆資料都是表格中的唯一值，是用來獨一無二地確認一個表格中的每一行資料。  --不允許為空--
* 組合鍵 (Composite Key) : 主鍵包含一或多個欄位。  --可以有重複的，也可以是空值--
* 外來鍵 (FOREIGN KEY) : 一個(或數個)指向另外一個表格主鍵的欄位，是為了確定只有被准許的資料值才會被存入。
* 索引 (INDEX) : 常用來當作查詢條件的欄位。
* 唯一 (UNIQUE) : 資料不能重複的欄位。  --可以接受NULL--

***

[變數命名規則](https://ithelp.ithome.com.tw/articles/10108301)
* 命名規則 : 
1. Python 用底線
1. JS 用駝峰式
1. SQL 用大寫

***

* 原先用陣列取出，後把陣列換成選取資料庫(可以用where設定選取條件)

***

[網路基礎知識](http://120.105.184.250/peiyuli/network-1/%E7%B6%B2%E8%B7%AF%E5%9F%BA%E7%A4%8E%E7%9F%A5%E8%AD%98.htm) & 
[常見的連接埠](https://web.mit.edu/rhel-doc/4/RH-DOCS/rhel-sg-zh_tw-4/ch-ports.html)

1.SMTP 預設port:25

2.HTTP 預設port:80

3.HTTPS 預設port:443

***

[使用 pm2 啟動 Node.js cluster 以提升效能](https://larrylu.blog/nodejs-pm2-cluster-455ffbd7671) &
[好 pm2, 不用嗎？](https://medium.com/learn-or-die/%E5%A5%BD-pm2-%E4%B8%8D%E7%94%A8%E5%97%8E-fc7434cc8821)
* linode + pm2 
```
root@localhost:~/pub6# vim run1.sh
root@localhost:~/pub6# ls
app          _footer.md  README.md  run.sh       static
favicon.ico  pm2run.sh   run1.sh    _sidebar.md  web
root@localhost:~/pub6# chmod +x run1.sh      // +x 開權限給檔案
root@localhost:~/pub6# ls
app          _footer.md  README.md  run.sh       static
favicon.ico  pm2run.sh   run1.sh    _sidebar.md  web
root@localhost:~/pub6# cat pm2run.sh
開啟 : pm2 start ./run.sh -f --cron="*/30 * * * *"      // + --cron= 定期告知
關掉使用 : pm2 stop ./run.sh
刪掉 : pm2 delete name

```