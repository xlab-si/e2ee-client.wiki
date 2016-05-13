[Crypton](https://github.com/SpiderOak/crypton) is a wonderful crypto project which has undergone two security audits. However, when developing E2EE client it turned out that encryption/decryption of files larger than a few MB is really slow. This is due to the following:
* Crypton uses AES256 in Galois/Counter Mode (GCM) for encryption. In general this is really fast, but here we are talking about Javascript. And although Crypton uses a mature and well-known [SJCL](https://github.com/bitwiseshiftleft/sjcl) for cryptography, the AES256 GCM speed is far from the implementations in other languages.
* Each ciphertext that is exchanged between the client and the server is signed using Elliptic Curve Digital Signature Algorithm (ECDSA). Before the ciphertext is signed, it is hashed using SHA256. Here, once again, the Javascript implementation of crypto algorithm is awfully slow.
* Crypton uses JSON.parse(JSON.stringify(object)) calls for cloning the objects. This is extremely slow when objects are large.

To enable at least a decent speed of encryption/decryption operations in E2EE client, we needed to optimize SJCL and Crypton for speed. Note that one solution might be to introduce a newer, faster crypto library in a Crypton (like [tweetnacl-js](https://github.com/dchest/tweetnacl-js) is used in [miniLock](https://github.com/kaepora/miniLock)), but this would require huge modifications of Crypton and a new security audit. Thus we decided to speed up the SJCL and to avoid unnecessary slow operations in Crypton. The optimizations we made are described in the next subsections.

## SJCL encryption optimization

To improve encryption/decryption speed we chose to use CCM (Counter with CBC-MAC) mode of operation instead of the GCM. CCM is an authenticated encryption algorithm (as is GCM) and thus provides both, authentication and confidentiality. CCM is generally not faster than GCM, however in the newest versions of SJCL there is a [CCM implementation](https://github.com/bitwiseshiftleft/sjcl/blob/master/core/ccmArrayBuffer.js) which uses [ArrayBuffers](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/ArrayBuffer) instead of SJCL [bitArrays](https://bitwiseshiftleft.github.io/sjcl/doc/symbols/sjcl.bitArray.html). This implementation of CCM is significantly faster, but unfortunately it has some bugs which needed to be resolved:
* it does not work for any message length
* it doesn't support serialization
* it omits checking for a sufficient initialization vector length

These issues have been fixed [here](https://github.com/bitwiseshiftleft/sjcl/pull/244) (not accepted in the main SJCL repository).

## SHA speed optimization

It turned out SJCL SHA function can be significantly optimized simply by replacing Javascript Arrays with [Uint32Arrays](https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Global_Objects/Uint32Array) to avoid an awfully slow [splice](https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Global_Objects/Array/splice) operation. Thus we were able to speed up SHA256 for approximately 50 times and SHA-512 for approximately 15 times. The optimization has been [merged](https://github.com/bitwiseshiftleft/sjcl/commit/ade8ea33449a91406a9af3e133c9374e0133b891) into the main SJCL repository.

However, even with this optimization SJCL hashing was slow. For this reason we replaced it with [BLAKE2s.js](https://github.com/dchest/blake2s-js).

## Cloning objects optimization

This was easy, we simply replaced:

`var copiedObject = JSON.parse(JSON.stringify(object));`

with JQuery call:

`var copiedObject = $.extend(true, {}, object);`

## Performance results

Using the modifications described above, the E2EE Client performance improved significantly below 1MB/s. The following table shows the performance of encryption before and after optimizations. Note that conversion is needed in the latter case to convert data from bitArray to ArrayBuffer.

|         | Encryption (of 1MB)           | Conversion (of 1MB)  | SJCL Hashing (of 1MB) | Enc + Conv + Hash (of 1MB) |
| ------------- |:-------------:| -----:| -----:| -----:| 
| Chrome before optimizations      | 7004ms | 0ms | 2733ms | 9737ms |
| Chrome after optimizations     | 139ms      |   35ms | 50ms | 224ms|
