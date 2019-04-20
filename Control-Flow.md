## User Sign Up

***

1.0 [Angular] Collect email & password from the user.
    
   > 1.0.a. Create a Firebase Authentication object
    
   > 1.0.b. Create a document in Firestore `users` collection

   > 1.0.c. Mark the user as online in their document

***

2.0 [Express] Generate a public/private key pair.
    
   > 2.0.a. Call `rsa.generate()`

***

3.0 [Express] Add the public key to the user's Firestore document.

***

3.1 [Angular] Collect a pin from the user

***

4.0 [Express] Call `aes256encrypt(usersPin, PrivateKey)`.

***

5.0 [Express] Express makes response with encrypted private key.

***

6.0 [Angular] Pass completed user object to Express.

   > 6.0.a. [Express] Submit completed user object to Firestore

***

7.0 [Angular/Express] User is marked as logged in or they are asked to login.

***

## Message Sending

***

8.0 [Angular/Express] On send button clicked:

   > 8.0.a. [Angular] Post SenderUID, SenderPKey, Title, Msg

   > 8.0.b. [Express] `rsa.encrypt({key: SenderPKey}, new Buffer(Msg)) = SenderEMsg`

***

8.1 [Express] Retrieve PubKey for every recipient

***

8.2 [Express] For each recipient: `rsaEncrypt({key: rPubKey}, Buffer(EMsg={SenderKey: SenderPKey, Msg: SenderEMsg})) = EEMsg`

***

8.3 [Express] Generate conversation object and store it in Firestore

***

8.4 [Express] Get the conversation's document id and add it to the user's document.

***

9.0 [Angular] Update user's conversation list history, request conversation object from Express.

***

## Displaying Messages

***

9.1 [Angular] Update user's conversation list history, request conversation object from Express.

***