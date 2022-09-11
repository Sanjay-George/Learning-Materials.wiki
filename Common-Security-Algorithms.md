## SSH 
Secure Shell is a protocol that allows users to securely login into remote machines over unsecure (public) network.

### How does it work?
**Before login:**
1. Create a SSH key pair 🗝️🔑 - public and private key. Only the client must have the private key. Public key should be deployed to the server. (For cloud 🌦️ servers, this is usually done by cloud-init)

**During Login:**
1. Client 👰 informs the server 🖥️ which public key to use 
2. Server 🖥️ does the following
* Generate a random string `rand_string`
* Encrypt the random string with the public key `encrypted_string = encrypt(rand_string, public_key)`
* Send the encrypted string back to the client

3. On receiving the encrypted string, client 👰 does the following:
* Decrypt the random string using its private key `rand_string = decrypt(encrypted_string, private_key)`
* Use MD5 Hashing over the decrypted random string concatenated with the sessionid `client_hash = md5(rand_string, session_id)`
* Send the generated hash `client_hash` to the server.

4. On receiving the hash, the server 🖥️
* Creates its own hash by hashing the random string concatenated with sessionid `server_hash = md5(rand_string, session_id)`
* Compares the hash sent by client with the hash generated on server. `compare(client_hash, server_hash)`

If the hashes match, the connection is secure, and login is permitted.

## TLS (HTTPS)
https://www.youtube.com/watch?v=67kItGjvRs0&ab_channel=ByteByteGo

## PKI
https://easy-rsa.readthedocs.io/en/latest/intro-to-PKI/
