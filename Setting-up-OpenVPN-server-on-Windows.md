## Articles
1. https://openvpn.net/community-resources/how-to/#installing-openvpn
2. https://easy-rsa.readthedocs.io/en/latest/#easy-rsa-3
3. https://github.com/OpenVPN/easy-rsa/blob/master/README.quickstart.md

## Overview
1. Install OpenVPN on windows
2. Download EasyRSA for PKI setup 
3. Build CA and generate certs and keys
4. Distribute keys to client (use SSH or secure email)
5. Connect

## Steps in detail
### Build CA and Generate certs and keys

**1. Build CA**
* Run `./easyrsa build-ca`
* Set up secure password for the CA. This will be asked later while generating / signing requests.

**2. Generate Diffie Hellman params**
* Run `./easyrsa gen-dh`
* This should generate `dh.pem` file

**3. Generate private key and request for client**
* Run `./easyrsa gen-req <client_name>`
* Enter CA password 
* Should generate private key and request in `./private` and `./reqs` folders

**4. Import and sign request (private keys)**
* ` ./easyrsa import-req /tmp/path/to/import.req <requestName>` 
* ` ./easyrsa sign-req <type> <requestName>`

`<type>` can be one of `client`, `server`, `ca`

* This will generate signed certificate in `./issued` folder with the provided `<requestName>`


### Distribute keys
![image](https://user-images.githubusercontent.com/10389062/189534585-d5a4365d-cfb4-4823-ad9e-22982da01753.png)




