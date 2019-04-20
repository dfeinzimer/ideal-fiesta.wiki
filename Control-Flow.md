1. [Angular] Collect email & password from the user.
    
    > 1a. Create a Firebase Authentication object
    
    > 1b. Create a document in Firestore `users` collection

    > 1c. Mark the user as online in their document

***

2.0 [Express] Generate a public/private key pair.
    
    > 2.0.a. Call `rsa.generate()`

***

3.0 [Express] Add the public key to the user's Firestore document.

***

3.5 [Angular] Collect a pin from the user

***

4.0 [Express] Call `aes256encrypt(usersPin, PrivateKey)`.

***