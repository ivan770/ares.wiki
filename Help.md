# Error descriptions

## Error while writing ... data
* Check that you are not trying to use directory as destination (you can create file inside directory).
* Your user might have insufficient permissions to use destination.
* There might be troubles while using snap package. You can try using binary from project repository.

## Unable to open file
* Check that you are not trying to use directory as source (you can read files inside directory).
* Your user might have insufficient permissions to use source.
* There might be troubles while using snap package. You can try using binary from project repository.

## Invalid encryption key
* If you are decrypting file, check that the key you are using is correct.
* HMAC signature validation failed. Your file might have been edited while in transit.
> You can add `-i` flag to ignore signature check. **This may lead to file validity issues**.

## Invalid file format
* You can only decrypt files, that were encrypted in ares.
* Your source file might be corrupted.

## IO error
* There was an error while ares tried to interact with you. Check your OS, terminal settings