<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS475/gh-pages/_pages/Activities/liascript-socket.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->
# Socket Programming

A socket is how your program talks to the network. Today you read a working client and server, make them handle many connections at once, and compare TCP and UDP in code.

**By the end of today you can:**

- Write a client that connects to a server and makes a request
- Explain how a server handles many connections at the same time
- Compare TCP and UDP socket programs

<details><summary>Speaker notes</summary>

Every assignment from here on depends on sockets. Read the examples before you write anything. The code is short, and most of the learning is in noticing what each line is for. Examples are in Java and Python, so you will see the same ideas in two languages.

</details>

## TCP Socket Programming

- [Socket Programming Tutorial](https://www.baeldung.com/a-guide-to-java-sockets)
- [Threaded Socket Programming Example](https://www.infoworld.com/article/2853780/socket-programming-for-scalable-systems.html)
- [Open the Threaded Socket Client Example](https://www.billmongan.com/Ursinus-CS475/assets/code-viewer.html?zip=https%3A%2F%2Fraw.githubusercontent.com%2FBillJr99%2FUrsinus-CS475%2Fgh-pages%2Ffiles%2Freplit%2FThreadedSocketClientExample.zip&title=Threaded%20Socket%20Client%20Example)
- [Open the Threaded Socket Server Example](https://www.billmongan.com/Ursinus-CS475/assets/code-viewer.html?zip=https%3A%2F%2Fraw.githubusercontent.com%2FBillJr99%2FUrsinus-CS475%2Fgh-pages%2Ffiles%2Freplit%2FThreadedSocketServerExample.zip&title=Threaded%20Socket%20Server%20Example)

**Discuss:** What port number does your server socket use, and what port should your client use to connect?

**Discuss:** How do we free up the primary server socket port for subsequent connections, so that they can be handled simultaneously?

**Do:** Create a socket to connect to your favorite web server and make an HTTP request, printing its response to the screen.

<details><summary>Speaker notes</summary>

Start with the client, since it is the smaller program. A client connects to a known address and port, and a server waits on one. Ask which side picks its port number, and which side lets the operating system pick. For the server, look for the line that hands a new connection to a separate thread.

</details>

## Multithreaded TCP Socket Programming

- [Open the Multi Threaded Socket Client Example](https://www.billmongan.com/Ursinus-CS475/assets/code-viewer.html?zip=https%3A%2F%2Fraw.githubusercontent.com%2FBillJr99%2FUrsinus-CS475%2Fgh-pages%2Ffiles%2Freplit%2FMultiThreadedSocketClientExample.zip&title=Multi%20Threaded%20Socket%20Client%20Example)
- [Open the Multi Threaded Socket Server Example](https://www.billmongan.com/Ursinus-CS475/assets/code-viewer.html?zip=https%3A%2F%2Fraw.githubusercontent.com%2FBillJr99%2FUrsinus-CS475%2Fgh-pages%2Ffiles%2Freplit%2FMultiThreadedSocketServerExample.zip&title=Multi%20Threaded%20Socket%20Server%20Example)

**Discuss:** What is different about this example? What can it do that the prior example cannot?

**Discuss:** Suppose you have multiple concurrent chat connections, but only one `System.in` standard input stream. How might you determine which socket should send each line that the user types in?

**Do:** Run the client and server from the first example, and then from this one. Write down what you can do now that you could not before.

<details><summary>Speaker notes</summary>

Compare the two pairs of files side by side. The difference is small in code, and large in behavior. For the second question, think about how a chat program decides who a typed line is for, and what the user has to say to choose.

</details>

## TCP Socket Programming with Python

- [Open the Python Client Socket](https://www.billmongan.com/Ursinus-CS475/assets/code-viewer.html?zip=https%3A%2F%2Fraw.githubusercontent.com%2FBillJr99%2FUrsinus-CS475%2Fgh-pages%2Ffiles%2Freplit%2FPythonClientSocket.zip&title=Python%20Client%20Socket)
- [Open the Python Server Socket](https://www.billmongan.com/Ursinus-CS475/assets/code-viewer.html?zip=https%3A%2F%2Fraw.githubusercontent.com%2FBillJr99%2FUrsinus-CS475%2Fgh-pages%2Ffiles%2Freplit%2FPythonServerSocket.zip&title=Python%20Server%20Socket)

**Discuss:** Do you think this program would work with the Java socket programs? Why or why not?

**Do:** List what the Python client sends and what the Java server expects to receive. Compare the two lists.

<details><summary>Speaker notes</summary>

A socket only sends bytes. It does not know about Java or Python. Ask what two programs must agree on before they can understand each other, and what the Java program might do with a string that the Python program wrote.

</details>

## UDP Socket Programming

- [Example UDP Socket Program](https://www.baeldung.com/udp-in-java)

**Discuss:** Describe, in your own words, the behavior of the client and the server in this example.

**Discuss:** How does a UDP socket program differ from a TCP socket program, in terms of its design and behavior?

**Do:** In the TCP and UDP examples, find the line where a connection is made. Say what the UDP program does in its place.

<details><summary>Speaker notes</summary>

UDP has no connection. Ask what that does to the server, which can no longer wait for a client to connect and then hand it to a thread. Each message carries its own return address instead.

</details>

## Wrap-Up

**Exit question (in your notebook):** What does a server need to do so that one slow client does not stop everyone else?

<details><summary>Speaker notes</summary>

Next you use this to build the pieces of an application protocol yourself. Keep your notes on the examples open while you work, since each assignment starts from them.

</details>
