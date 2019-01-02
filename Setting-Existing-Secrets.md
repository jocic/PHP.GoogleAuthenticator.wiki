Setting an existing, ex. loaded, secret is extremely simple.

```php
$existingSecret = "3SJRXZHGUVHAGD7R"; // Maybe It's Fetched From The Database

$secret = new Jocic\GoogleAuthenticator\Secret();

$secret->setValue($existingSecret);
```