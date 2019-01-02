Currently, you can only generate QR code remotely by utilizing Google's API. Upcoming version will change that, but until that happens, use the following snippet.

```php
$qr = Jocic\GoogleAuthenticator\Qr\Remote\GoogleQr($account, "/my/storage/directory");

$qrAbsoluteLocation = $qr->getAbsoluteLocation();
$qrRelativeLocation = $qr->getRelativeLocation();
```

You can, of course, always just instantiate an object and set parameters later.

```php
$qr = Jocic\GoogleAuthenticator\Qr\Remote\GoogleQr();

$qr->setStorageDirectory("/my/storage/directory");
$qr->setAccount($account);

$qrAbsoluteLocation = $qr->getAbsoluteLocation();
$qrRelativeLocation = $qr->getRelativeLocation();
```

QR codes are generated only once, when the location is initially requested, but you can always regenerate them if something goes wrong using the "regenerate" method. Aslo, keep in mind that, using the "generate" method before requesting QR code's location may improve overall performance if implemented correctly.