Here is how you validate user-provided codes.

### Importing Namespace

```php
use Jocic\GoogleAuthenticator\Validator;
```

### Example

```php
$validator = new Validator();

if ($validator->isCodeValid($code, $user->mfa_token)) {
    // Handle Valid Code
} else {
    // Handle Invalid Code
}
```