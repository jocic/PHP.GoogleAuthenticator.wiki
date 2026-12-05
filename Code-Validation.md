Here is how you validate user-provided codes.

### Importing Namespace

```php
use Jocic\GoogleAuthenticator\Validator;
```

### Account Definition

```php
$account = new Account();

$account->setSecret("RMB4AMUMDHODBYNR");
```

### Code Validation

```php
$validator = new Validator();

if ($validator->isValid($code, $account)) {
    // Handle Valid Code
} else {
    // Handle Invalid Code
}
```