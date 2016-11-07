The Slingapp site features a testing framework that allows anyone to quickly run or add a new test. 
The testing page can be accessed by going to http://testing.slingapp.net/testing. 

##Directory
Test scripts should be placed in the ```/testing/tests/``` directory.

##Structure
Tests should include two directives:
* ```Test Name:```
* ```Description:```
These should be placed in comments, so they do not affect code.

`Test Name` is the name of the test as it appears on the testing page, and `Description: ` is the description of the test.  
In order for the directives to work, they must appear exactly as they do in the bulleted list.  There must be a colon and a space after them.

The specific regular expressions that the file looks for are: 
```
(?<=Test Name:) [a-zA-Z0-9 ]+?(?=\n|\r)
    and
(?<=Description:).+(?=\n|\r)
```

##Tests should attempt to not echo or print anything.  Use asserts instead.

###Asserts
Make sure you use them.  Every test script is wrapped in a wrapper script that sets up the test environment correctly.  Asserts make testing easy. Use them and avoid echoing anything.  Look at the example code below for pointers.  


###Cleanup
Create a function called ```cleanup()``` that does cleanup.  This function will always run, even if there are fatal errors.  You should only put essential operations that you KNOW will work here.  If any of these operations fail, it is likely that nothing will catch them and everything will be ruined.  If you do not need to do any cleanup, you do not need a cleanup function.


#Example Test Script
```php
<?php

//Test Name: User GET POST
//Description: Simulates an actual user running multiple POST and GET requests in order to make sure the public facing API works as intended.



require_once realpath($_SERVER['DOCUMENT_ROOT']) . "/assets/php/StdHeader.php";
require_once "Account.php";

$user = "testuser";
$password = "testpassword";
$email = "testuser@testsite.net";

//create new account via public api


$returns = file_get_contents("http://localhost/api/account.php?action=register&user=$user&pass=$password&email=$email");
assert(strpos($returns, "User registered") !== false, "Assert that 'User registered' found in page source.");

$returns = file_get_contents("http://localhost/api/account.php?action=register&user=$user&pass=tespass&email=$email");
assert(strpos($returns, "User already exists") !== false, "Assert that registering a user with the same username isnt allowed");

$returns = file_get_contents("http://localhost/api/account.php?action=gettoken&user=$user&pass=$password");

$account = new Account($user, $password);
assert(json_decode($returns)->token == $account->getToken(),"Assert that gettoken api call returns correct token");

$token = json_decode($returns)->token;
$returns = file_get_contents("http://localhost/api/account.php?action=gentoken&token=$token");
$token = json_decode($returns)->token;
$account=new Account($token);
$token = $account->getToken();
echo $token;
assert(json_decode($returns)->token == $token, "Assert that genToken api call works.");

cleanup();

function cleanup(){
    try{
        $account = new Account("testuser", "testpassword");
        $account->removeFromDatabase();
    }catch (Exception $e){
        echo $e->getMessage();
    }
}
```