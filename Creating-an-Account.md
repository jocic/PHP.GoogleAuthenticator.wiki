Account objects are used to hold service and various account details. Use the following snippet if you want to create an account.

```php
$secret  = new Jocic\GoogleAuthenticator\Secret();
$account = new Jocic\GoogleAuthenticator\Account("Hosting ABC", "John Doe", $secret);
```

Alternatively, you can instantiate an object and set parameters later.

```php
$secret  = new Jocic\GoogleAuthenticator\Secret();
$account = new Jocic\GoogleAuthenticator\Account();

$account->setServiceName("Hosting ABC");
$account->setAccountName("john@doe.com");
$account->setAccountSecret($secret);
```