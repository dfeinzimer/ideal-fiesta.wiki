## User Sign Up

***

1.0 [Angular] Collect email & password from the user.
    
   > 1.0.a. Create a Firebase Authentication object
    
   > 1.0.b. Create a document in Firestore `users` collection

   > 1.0.c. Mark the user as online in their document

   > 1.0.d. `POST` to `localhost/genpair` with JSON object containing key: `UID`
      
      > Ex: `{ "UID": "OpP2dh08dzdVbtuohUbCX1WwVY93" }`

***

2.0 [Express] Generate a public/private key pair. 
    
   > 2.0.a. Call `keypair.keypair()`

***

3.0 [Express] Add the public key to the user's Firestore document.

***

3.1 [Angular] Collect a pin from the user

   > 3.1.a. `POST` to `localhost/submitpin` with JSON object containing keys: `PIN` & 'PRIVATE'
      
      > Ex: `{ "PIN":"01234", "PRIVATE":"<privatekey>" }`


***

4.0 [Express] Perform aes256 with args PIN and PRIVATE)`.

***

5.0 [Express] Express makes response with encrypted private key.

***

6.0 [Angular] Pass completed user object to Express.

   > 6.0.a. [Express] Submit completed user object to Firestore

***

7.0 User is marked as logged in or they are asked to login.

   > 7.0.a. [Angular] `POST` to `localhost/setonline` with JSON object containing key: `UID`
      
      > Ex: `{ "UID": "OpP2dh08dzdVbtuohUbCX1WwVY93" }`

   > 7.0.b. [Express] Process request

   > 7.0.c. [Angular] Receive: "OK"

***

## Starting A New Conversation ~Message Sending~

***

8.0 [Angular/Express] On send button clicked:

   > 8.0.a. [Angular] `POST` to `localhost/newconvo` with JSON object containing keys: 

       `SenderUID`,

       `[ReceiverUID]`,

       `SenderPrivate`,

       `Title`,

       `Msg`

   > 8.0.b. [Express] SenderEMsg = `aes.encrypt(SenderPrivate, Date.now()+Msg)

***

8.1 [Express] Retrieve ReceiverPublic for every recipient

***

8.2 [Express] For each recipient: 

   > 8.2.a. [Express] SenderEEMsg = `aes.encrypt(ReceiverPublic, SenderEMsg)

***

8.3 [Express] Generate conversation object and store it in Firestore

***

8.4 [Express] Get the conversation's document id and add it to the user's document.

***

## Displaying Messages

***

9.0 [Angular] Update user's conversation list history, request conversation object from Express.

   > 9.0.a. `POST` to `localhost/getconvos` with JSON object containing key: `UID`
      
      > Ex: `{ "UID": "OpP2dh08dzdVbtuohUbCX1WwVY93" }`



***

9.1 [Angular] On user selects chat: prompt for pin, request the messages from Express w/ PIN, UID, ConvoID

   > 9.1.a. `POST` to `localhost/getmsg` with JSON object containing key: `message_id`, and a few more fields to be defined soon.
      
      > Ex: `{ "message_id": "0ZAgz9jtOEyb3bvmVbrt" }`

***

9.2 [Express] Should be tracking last sent conversation. Send the next message in the queue. 

***

9.3 [Express] Run two rounds of decryption:

   > 9.3.a. [Express] `aesDecrypt(aesDecrypt(UID.PrivateKey,Pin), EEMsg) = EMsg`

   > 9.3.b. [Express] `rsaDecrypt(senderPKey, Msg) = Plaintext`


***

9.4 [Express] /Post [Plaintext messages]  

***