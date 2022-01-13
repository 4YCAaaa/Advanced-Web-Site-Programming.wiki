# PHP Regular Expressions & PHP Forms - Required Fields

[PHP正則表達式](https://www.w3schools.com/php/php_regex.asp)

* 正則表達式:

  * 正則表達式是形成搜索模式的字符序列。當您在文本中搜索數據時，您可以使用此搜索模式來描述您要搜索的內容。

  * 正則表達式可以是單個字符，也可以是更複雜的模式。

  * 正則表達式可用於執行所有類型的文本搜索和文本替換操作。

* 這三種正則表達式函數是在 PHP 中常使用的:

  * preg_match()

  * preg_match_all()

  * preg_replace()

```php
//preg_match()
<?php
$str = "Visit W3Schools";
$pattern = "/w3schools/i";
echo preg_match($pattern, $str); // Outputs 1
?>

//preg_match_all()
<?php
$str = "The rain in SPAIN falls mainly on the plains.";
$pattern = "/ain/i";
echo preg_match_all($pattern, $str); // Outputs 4
?>

//preg_replace()
<?php
$str = "Visit Microsoft!";
$pattern = "/microsoft/i";
echo preg_replace($pattern, "W3Schools", $str); // Outputs "Visit W3Schools!"
?>
```

***

[Required Fields](https://www.w3schools.com/php/php_form_required.asp)

* PHP - Required Fields

```php

<?php
// define variables and set to empty values
$nameErr = $emailErr = $genderErr = $websiteErr = "";
$name = $email = $gender = $comment = $website = "";

if ($_SERVER["REQUEST_METHOD"] == "POST") {
  if (empty($_POST["name"])) {
    $nameErr = "Name is required";
  } else {
    $name = test_input($_POST["name"]);
  }

  if (empty($_POST["email"])) {
    $emailErr = "Email is required";
  } else {
    $email = test_input($_POST["email"]);
  }

  if (empty($_POST["website"])) {
    $website = "";
  } else {
    $website = test_input($_POST["website"]);
  }

  if (empty($_POST["comment"])) {
    $comment = "";
  } else {
    $comment = test_input($_POST["comment"]);
  }

  if (empty($_POST["gender"])) {
    $genderErr = "Gender is required";
  } else {
    $gender = test_input($_POST["gender"]);
  }
}
?>

```
