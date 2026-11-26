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

$secret->setValue("YPPMQXR6UGWBP3UI");
```

### Regenerating Value

```php
$secret = new Secret();

$secret->reset();
```