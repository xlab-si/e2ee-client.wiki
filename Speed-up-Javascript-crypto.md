[Crypton](https://github.com/SpiderOak/crypton) is a wonderful crypto project which has undergone two security audits. However, the encryption/decryption of files larger than a few MB is really really slow. This is due to the following:
* Crypton uses AES256 in Galois/Counter Mode (GCM) for encryption. In general this is really fast, but here we are talking about Javascript. And although Crypton uses a mature and well-known [SJCL](https://github.com/bitwiseshiftleft/sjcl) for cryptography, the AES256 GCM speed is far from the implementations in other languages.
* Each ciphertext that is exchanged between the client and the server is signed using Elliptic Curve Digital Signature Algorithm (ECDSA). Before the ciphertext is signed, it is hashed using SHA256. Once again, the Javascript implementation of this algorithm is awfully slow.
* Crypton uses JSON.parse(JSON.stringify(object)) calls for cloning the objects. This is extremely slow when objects are large.

Addressing performance issues...
