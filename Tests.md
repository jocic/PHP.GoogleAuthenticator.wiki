Following unit tests are available:

*   **Essentials**
*   **Library**
*   **Encoders**

Reference the examples below if you ever need to run them.

### Installing Dependencies

```bash
bash ./scripts/composer.sh install
```

### Running Unit Tests

```bash
bash ./scripts/phpunit.sh --testsuite essentials
bash ./scripts/phpunit.sh --testsuite library
bash ./scripts/phpunit.sh --testsuite encoders
```