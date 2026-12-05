Account objects are used to hold minimal amount of account details and to simplify OTP generation.

### Importing Namespace

```php
use Jocic\GoogleAuthenticator\Account;
```
### Example 1

```php
$account = new Account("Big Corp (Admin Section)", "john@doe.com", "RMB4AMUMDHODBYNR");
```
### Example 2

```php
$account = new Account();

$account->setService("Big Corp (Admin Section)");
$account->setIdentifier("john@doe.com");
$account->setSecret("RMB4AMUMDHODBYNR");
```