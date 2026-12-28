<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS475/gh-pages/_pages/Activities/liascript-securityprivacy.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->
# Security and Privacy

The Internet was not built with security in mind, so we add it on top. Today we build public key cryptography by hand with a paper puzzle, and then see how certificates, TLS, IPSec and firewalls use it.

**By the end of today you can:**

- Explain why security and privacy had to be added to the Internet later
- Describe the protocols for authentication, authorization and non-repudiation
- Explain the role of cryptography in security and privacy, and its underlying algorithms
- Explain and carry out public-key cryptography
- Explain how a digital signature enforces non-repudiation

<details><summary>Speaker notes</summary>

Every protocol we have studied trusts the layers around it. Today we stop trusting. Someone might read our messages, change them, or pretend to be someone else, and we need a tool for each of those. Public key cryptography is the tool that makes most of the others work, so we spend the first part of class building it with pencil and paper.

</details>

## Public-Key Cryptography

![Public Key Map from CSUnplugged, shared under a Creative Commons BY-NC-SA 4.0 License](https://raw.githubusercontent.com/BillJr99/Ursinus-CS475/gh-pages/images/activity-securityprivacy/csunplugged-public-map.png)

The CS Unplugged materials are shared by [CSUnplugged](https://raw.githubusercontent.com/uccser/cs-unplugged-classic/90578e4130f6ee9e53e20d551dec7512ad48296b/static/documents/activities/public-key-encryption/unplugged-18-public_key_encryption_0.pdf) under a [Creative Commons BY-NC-SA 4.0 License](http://creativecommons.org/licenses/by-nc-sa/4.0/).

**Do:** Work with a partner, one step at a time.

1. Choose a secret numeric value that you want to send securely to your partner.
2. Fill in the nodes of the public map with integers that add up to the secret value you chose.
3. For each node, replace the value with the sum of itself plus the original values found in the adjacent neighbors.
4. Send this graph to your partner.

**Discuss:** Can your partner figure out the value without any help? (Probably not!)

<details><summary>Speaker notes</summary>

Give teams a few minutes and let them struggle with step 4. The point is that the graph is a message that anyone can read, and only a special partner can decode. Do not explain how it works yet. The next slide has the key.

</details>

## The Private Map

**Do:** Your partner, and only your partner, looks at the Private Map, which highlights the nodes that should be added together to get the value. Open the [first private map](https://raw.githubusercontent.com/BillJr99/Ursinus-CS475/gh-pages/images/activity-securityprivacy/csunplugged-private-map.png) and the [second private map](https://raw.githubusercontent.com/BillJr99/Ursinus-CS475/gh-pages/images/activity-securityprivacy/csunplugged-private-map2.png) when your partner has sent you a graph.

**Discuss:** How did this work? If every student used a unique "map", how could you use this approach to send data securely to anyone?

<details><summary>Speaker notes</summary>

The public map is like a padlock that anyone can snap shut, and the private map is the key. Ask what would happen if two students used the same map. Then ask how this compares with the MiniCrypto assignment, where you made a public and a private key.

</details>

## Digital Signatures

![Public Key Map from CSUnplugged, shared under a Creative Commons BY-NC-SA 4.0 License](https://raw.githubusercontent.com/BillJr99/Ursinus-CS475/gh-pages/images/activity-securityprivacy/csunplugged-public-map2.png)

**Discuss:** If I encrypt something using someone's private map, who can decode it?

**Discuss:** If I encrypt something using my own public map, who can decode it?

**Discuss:** How could you use these maps to ensure that a particular person actually sent a particular value? How can I use this approach to ensure that the data I sent was not altered along the way?

**Do:** Write a rule of the form "Encrypt with ___ so that only ___ can read it" for secrecy, and another for proving who sent a message.

<details><summary>Speaker notes</summary>

Two different questions, two different directions. For secrecy, ask who should be able to read the message. For a signature, ask who should be able to prove who wrote it. Once you have both rules, you have non-repudiation, which is a long word for "you cannot say you did not send it."

</details>

## SSL Certificates

```javascript
const express = require('express')
const https = require('https')

const app = express();

// Usual routes
app.get('/test', (req, res) => {
    res.send("Hello World!");
});

const sslOptions = {
    key: fs.readFileSync('./private_key.pem'),
    cert: fs.readFileSync('./certificate_chain.pem'),
    ca: [
        fs.readFileSync('./cert_authority.cer') //,
        // ...
    ],
    ciphers: [
        "ECDHE-RSA-AES128-SHA256",
        "DHE-RSA-AES128-SHA256",
        "AES128-GCM-SHA256",
        "RC4",
        "HIGH",
        "!MD5",
        "!aNULL"
        ].join(':'),
};

const httpsServer = https.createServer(sslOptions, app);
httpsServer.listen(8443, () => {
    console.log("HTTPS Running");
});

// I suggest omitting this, otherwise you have a route that can be invoked in clear text!
const httpServer = http.createServer(app);
httpServer.listen(8080, () => {
    console.log("HTTP Running");
});
```

[Open the RESTful service example](https://www.billmongan.com/Ursinus-CS475/assets/code-viewer.html?zip=https%3A%2F%2Fraw.githubusercontent.com%2FBillJr99%2FUrsinus-CS475%2Fgh-pages%2Ffiles%2Freplit%2FRESTfulServiceExample.zip&title=RESTful%20Service%20Example)

**Discuss:** What is an SSL Certificate Chain? What is a Certificate Authority?

**Do:** Using this command, generate and use your own SSL certificate, add the files to a node.js program, and invoke an endpoint over https:

```text
openssl genrsa -out private_key.pem && openssl req -new -key private_key.pem -out csr.pem && openssl x509 -req -days 9999 -in csr.pem -signkey private_key.pem -out certificate_chain.pem
```

**Discuss:** Did you get a warning from your browser and, if so, why?

<details><summary>Speaker notes</summary>

The code is a small web server with a key and a certificate. The listing leaves out the `require` lines for `fs` and `http`, so add them when you run it. If the browser complains, read the warning aloud. It tells you exactly what the browser could not check.

</details>

## Signing of a Public Key by a Certificate Authority

![PublicKeyCertificateDiagram It](https://commons.wikimedia.org/w/index.php?title=Special:Redirect/file/PublicKeyCertificateDiagram_It.svg)

<small>Image: I, Giaros / CC BY-SA (<http://creativecommons.org/licenses/by-sa/3.0/>), via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:PublicKeyCertificateDiagram_It.svg)</small>

**Discuss:** Although you can self-sign a certificate, why might it be more authoritative to have a trusted third party validate your identity and sign your key to form a certificate?

**Do:** Look at the diagram and write down who signs what, and with which key.

<details><summary>Speaker notes</summary>

Connect this to your browser warning from the last slide. Your certificate was signed by you, and your browser has no reason to believe you. Ask whose signature the browser does believe, and how it got that list.

</details>

## SSL Handshake and Encryption

[Read this article on SSL certificates](https://tldp.org/HOWTO/SSL-Certificates-HOWTO/x64.html)

**Discuss:** Is the public and private key from the SSL certificate actually used to encrypt data between the client and server? Why or why not? If not, what is used instead?

**Do:** Skim the article and write down, in order, what the client and the server exchange before the first byte of page data.

<details><summary>Speaker notes</summary>

The article is short and worth reading closely. Ask how fast public key math is compared with the symmetric kind. Teams should decide which one is better for a big download.

</details>

## Transport Layer Security (TLS)

[![Full TLS 1.2 Handshake](https://commons.wikimedia.org/w/index.php?title=Special:Redirect/file/Full_TLS_1.2_Handshake.svg)](https://commons.wikimedia.org/wiki/File:Full_TLS_1.2_Handshake.svg)

<small>Image: Fleshgrinder, Public domain, via Wikimedia Commons</small>

**Discuss:** How do the two peers agree on the cipher algorithm to use?

**Discuss:** How do the two peers exchange their keys? How can they exchange keys securely?

**Discuss:** How might we prevent someone from re-ordering our encrypted packets, or from observing encrypted traffic and "replaying" it by resubmitting the traffic on our behalf?

**Do:** Follow the handshake picture and mark each message that carries a key, a list of choices, or a proof of identity.

<details><summary>Speaker notes</summary>

Read the handshake like the TCP one, as a short conversation. Start with who offers choices and who picks. Then ask what in an encrypted message would let a receiver tell the original from a copy that was sent later.

</details>

## IPSec for Virtual Private Networks (VPN)

[![Ipsec-ah](https://commons.wikimedia.org/w/index.php?title=Special:Redirect/file/Ipsec-ah.svg)](https://commons.wikimedia.org/wiki/File:Ipsec-ah.svg)

<small>Image: Mpk1024, CC BY-SA 4.0 (<https://creativecommons.org/licenses/by-sa/4.0>), via Wikimedia Commons</small>

[![Ipsec-esp-tunnel-and-transport](https://commons.wikimedia.org/w/index.php?title=Special:Redirect/file/Ipsec-esp-tunnel-and-transport.svg)](https://commons.wikimedia.org/wiki/File:Ipsec-esp-tunnel-and-transport.svg)

<small>Image: Mpk1024, CC BY-SA 4.0 (<https://creativecommons.org/licenses/by-sa/4.0>), via Wikimedia Commons</small>

[![Ipsec-modes](https://commons.wikimedia.org/w/index.php?title=Special:Redirect/file/Ipsec-modes.svg)](https://commons.wikimedia.org/wiki/File:Ipsec-modes.svg)

<small>Image: Ford prefect, CC BY 3.0 (<https://creativecommons.org/licenses/by/3.0>), via Wikimedia Commons</small>

**Discuss:** What is the difference between using IPSec in Transport mode and in Tunnel mode?

**Discuss:** Why might a tunnel be used together with an encrypted connection to provide Virtual Private Networking? Note that this is sometimes implemented with the Layer 2 Tunneling Protocol (L2TP) over IPSec.

**Do:** In the second picture, circle the part of the packet that is protected in each mode.

<details><summary>Speaker notes</summary>

Go back to the tunnel from the network layer unit. A tunnel hides the inner packet's path, and encryption hides its contents. Ask what each one gives you that the other does not, and what you would want for a laptop on a coffee shop network.

</details>

## Firewalls

[![Netfilter-packet-flow](https://commons.wikimedia.org/w/index.php?title=Special:Redirect/file/Netfilter-packet-flow.svg)](https://commons.wikimedia.org/wiki/File:Netfilter-packet-flow.svg)

<small>Image: Jan Engelhardt, CC BY-SA 3.0 (<https://creativecommons.org/licenses/by-sa/3.0>), via Wikimedia Commons</small>

**Discuss:** What are some sensible rules to block traffic, except traffic that you started, or incoming traffic to certain applications?

**Discuss:** What would you do if you wanted to allow an exception to these rules for a particular connection?

**Do:** Write three firewall rules in plain English for your own laptop. Put them in the order a firewall would check them.

<details><summary>Speaker notes</summary>

A firewall is a list of rules checked in order. The picture shows the path a packet takes through the checks on one operating system. Ask what the default should be when no rule matches, and why.

</details>

## Wrap-Up

**Exit question (in your notebook):** Choose one attack: reading a message, changing it, or pretending to be someone. Which tool from today stops it, and how?

**After class:**

- [Kurose Notes](http://www-net.cs.umass.edu/kurose_ross/ppt-8e/Chapter_8_v8.0.pptx)
- [HTTP Authorization Headers](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Authorization)

<details><summary>Speaker notes</summary>

This is where the course comes together. The MiniCrypto assignment gave you the math for public key encryption, and today's protocols use the same math with more machinery around it. Keep your exit answer, since it is a good review for the final.

</details>
