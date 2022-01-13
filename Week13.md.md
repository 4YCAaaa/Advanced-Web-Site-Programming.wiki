# PHP echo & print Statements & Global Variables - Superglobals

[PHP echo and print Statements](https://www.w3schools.com/php/php_echo_print.asp)

echo & print :

* echo & print 區別 : 

  * echo沒有返回值，可以帶多個參數（用法很少見），echo略快於print。

  * print返回值為 1，因此可以在表達式中使用，print可以帶一個參數。

* echo

```php

<?php
echo "<h2>PHP is Fun!</h2>";
echo "Hello world!<br>";
echo "I'm about to learn PHP!<br>";
echo "This ", "string ", "was ", "made ", "with multiple parameters.";
?>

```

* print

```php
<?php
print "<h2>PHP is Fun!</h2>";
print "Hello world!<br>";
print "I'm about to learn PHP!";
?>

```

***

[Global Variables - Superglobals](https://www.w3schools.com/php/php_superglobals.asp)

Global Variables - Superglobals :

* 是用來接收使用者在 HTML 表單的輸入值，好使伺服器得到資料後能反應給使用者

* PHP superglobal variables 類型　: $GLOBALS、$_SERVER、$_REQUEST、$_POST、$_POST、$_GET、$_FILES、$_ENV、$_COOKIE、$_SESSION

```php
// $GLOBALS
<?php
$x = 75;
$y = 25;
 
function addition() {
  $GLOBALS['z'] = $GLOBALS['x'] + $GLOBALS['y'];
}
 
addition();
echo $z;
?>

// $_SERVER
<?php
echo $_SERVER['PHP_SELF'];
echo "<br>";
echo $_SERVER['SERVER_NAME'];
echo "<br>";
echo $_SERVER['HTTP_HOST'];
echo "<br>";
echo $_SERVER['HTTP_REFERER'];
echo "<br>";
echo $_SERVER['HTTP_USER_AGENT'];
echo "<br>";
echo $_SERVER['SCRIPT_NAME'];
?>

// $_REQUEST
<html>
<body>

<form method="post" action="<?php echo $_SERVER['PHP_SELF'];?>">
  Name: <input type="text" name="fname">
  <input type="submit">
</form>

<?php
if ($_SERVER["REQUEST_METHOD"] == "POST") {
  // collect value of input field
  $name = $_REQUEST['fname'];
  if (empty($name)) {
    echo "Name is empty";
  } else {
    echo $name;
  }
}
?>

</body>
</html>

// $_POST
<html>
<body>

<form method="post" action="<?php echo $_SERVER['PHP_SELF'];?>">
  Name: <input type="text" name="fname">
  <input type="submit">
</form>

<?php
if ($_SERVER["REQUEST_METHOD"] == "POST") {
  // collect value of input field
  $name = $_POST['fname'];
  if (empty($name)) {
    echo "Name is empty";
  } else {
    echo $name;
  }
}
?>

</body>
</html>

// $_GET
<html>
<body>

<?php
echo "Study " . $_GET['subject'] . " at " . $_GET['web'];
?>

</body>
</html>

```

