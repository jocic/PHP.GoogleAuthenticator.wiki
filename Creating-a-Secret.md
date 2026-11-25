Secret is an encoded 80-bit value used for time-based one-time password (TOTP) generation.

It should ideally be unique for every user in your DB so you should perform an appropriate checks before assigning it.

### Importing Namespace

```php
use Jocic\GoogleAuthenticator\Secret;
```

### Getting Value

```php
$secret = new Secret();

echo $secret->getValue();
```

### Setting Value

```php
$secret = new Secret();

$secret->setValue($user->mfa_token);
```

### Regenerating Value

```php
$secret = new Secret();

$value_1 = $secret->generateValue(Secret::METHOD_BASE);
$value_2 = $secret->generateValue(Secret::METHOD_NUMERICAL);
$value_3 = $secret->generateValue(Secret::METHOD_BINARY);

$secret->setValue($value_1);
```