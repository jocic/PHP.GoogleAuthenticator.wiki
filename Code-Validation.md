Validating provided 6-digit codes is extremely simple, you just need to instantiate the validator and utilize the "isCodeValid" method.

```php
$validator = new Jocic\GoogleAuthenticator\Validator();

if (!$validator->isCodeValid($code, $account))
{
    // Handle Invalid Code
}
```