# PHP Error Handling & Open a Connection to MySQL

[常用模組 PHP 錯誤處理](https://iter01.com/445442.html)

PHP 程式的錯誤大概有3種類型：

1. 語法錯誤：語法錯誤最常見，且也容易修復。

1. 執行時錯誤：一般不會阻止PHP指令碼的執行，但會阻止當前要做的事情。輸出一條錯誤，但php指令碼繼續執行。

1. 邏輯錯誤：既不阻止指令碼執行，也不輸出錯誤訊息。

[PHP 异常处理](https://www.runoob.com/php/php-exception.html)

* 當異當異常被拋出時，其後的代碼不會繼續執行，PHP 會嘗試查找匹配的 "catch" 代碼塊，如果異常沒有被捕獲，而且又沒用使用 set_exception_handler() 作相應的處理的話，那麼將發生一個嚴重的錯誤（致命錯誤），並且輸出 "Uncaught Exception" （未捕獲異常）的錯誤消息。如果異常沒有被捕獲，而且又沒用使用 set_exception_handler() 作相應的處理的話，那麼將發生一個嚴重的錯誤（致命錯誤），並且輸出 "Uncaught Exception" （未捕獲異常）的錯誤消息。

```php
<?php 
// 創建一個有異常處理的函數 
function checkNum($number) 
{ 
if($number>1) 
{ 
throw new Exception("變數值必須小於等於 1"); 
} 
return true; 
} 

// 在 try 塊 觸發異常 
try 
{ 
checkNum(2); 
// 如果拋出異常，以下文本不會輸出 
echo '如果輸出該內容，說明 $number 變數'; 
}

 // 捕獲異常 
catch(Exception $e) 
{
echo 'Message: ' .$e->getMessage(); 
} 
?>

//得到_Message:變數值必須小於等於 1

```
* 多個異常:可以為一段腳本使用多個異常，來檢測多種情況，使用多個 if..else 或一個 switch ，或者嵌套多個異常。這些異常能夠使用不同的 exception 類，並返回不同的錯誤消息。

```php
<?php 
class customException extends Exception 
{ 
  public function errorMessage() 
{
// 錯誤資訊 
$errorMsg = '錯誤行號 '.$this->getLine().' in '.$this->getFile() .': <b>'.$this->getMessage().'</b> 不是一個合法的 E-Mail 位址'; return $errorMsg; 
} 
} 

$email = "someone@example.com"; 

try 
{ 
// 檢測郵箱 
if(filter_var($email, FILTER_VALIDATE_EMAIL) === FALSE) 
{ 
// 如果是個不合法的郵箱地址，拋出異常 
throw new customException($email); 
} 
// 檢測 "example" 是否在郵箱地址中 
if(strpos($email, "example") !== FALSE) 
{ 
throw new Exception("$email 是 example 郵箱"); 
} 
} 
catch (customException $e) 
{ 
echo $e->errorMessage(); 
} 
catch(Exception $e) 
{ 
echo $e->getMessage(); 
} 
?>

```
其他可閱讀補充資料:

[PHP 完善的 Error / Exception 的捕獲與處理](https://codertw.com/%E7%A8%8B%E5%BC%8F%E8%AA%9E%E8%A8%80/104912/)

[PHP Error Handling](https://www.w3schools.com/php/php_error.asp)

***

[Open a Connection to MySQL](https://www.w3schools.com/php/php_mysql_connect.asp)

* Open a Connection to MySQL

```

<?php
$servername = "localhost";
$username = "username";
$password = "password";

// Create connection
$conn = new mysqli($servername, $username, $password);

// Check connection
if ($conn->connect_error) {
  die("Connection failed: " . $conn->connect_error);
}
echo "Connected successfully";
?>

```

[PHP MySQL 字串連線](https://tw.godaddy.com/help/connecting-to-mysql-using-php-216)
* PHP MySQL 範例連線字串

```

?php
	//PHP 及 MySQL 範例資料庫連線語法。	

	//連線至資料庫
	
	$hostname="your_hostname";
	$username="your_dbusername";
	$password="your_dbpassword";
	$dbname="your_dbusername";
	$usertable="your_tablename";
	$yourfield = "your_field";
	
	mysqli_connect($hostname,$username, $password) or die ("html>script language='JavaScript'>alert('無法連線至資料庫！請稍後再重試一次。'),history.go(-1)/script>/html>");
	mysqli_select_db($dbname);
	
	# 查看記錄是否存在
	
	$query = "SELECT * FROM $usertable";
	
	$result = mysqli_query($query);
	
	if($result){
		while($row = mysqli_fetch_array($result)){
			$name = $row["$yourfield"];
			echo "Name: ".$name."br/>";
		}
	}
?>

```


