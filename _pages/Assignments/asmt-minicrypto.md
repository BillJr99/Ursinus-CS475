---
layout: assignment
permalink: /Assignments/MiniCrypto
title: "CS475: Computer Networks - Encrypted Chat Protocol"


info:
  coursenum: CS475
  points: 100
  goals:
    - To relate the mathematics of modern encryption systems to applied principles of information hiding
    - To implement mathematical theory in the Java programming language
    - To design and implement a network protocol with a client and a server
  first_draft:
    description: "A short first draft, scored 1 to 3 in each category. Submit it by its due date and use the feedback in your final draft."
    rubric:
      - description: "Plan"
        one: "No plan yet."
        two: "A plan with gaps: some steps, but not how you will test them."
        three: "A clear plan: the steps, the data you need, and how you will check it works."
      - description: "Chat with threads"
        one: "No threads or sockets yet."
        two: "A socket connects, but there are no separate send and receive threads yet."
        three: "A threaded server and client send and receive messages at the same time."
      - description: "Key generation and encrypt/decrypt"
        one: "No key code yet."
        two: "Keys are generated, or encrypt and decrypt exist, but not both working."
        three: "Keys are generated and a value encrypted with the public key decrypts with the private key."
      - description: "Questions for feedback"
        one: "No questions or notes."
        two: "A question or a blocker is described, but not what you tried."
        three: "Specific questions about what is hard, with what you already tried."
      - description: "Submitted on time"
        one: "Submitted more than 5 days late or not before it closed."
        two: "Submitted 2 to 5 days late (10% off per day)."
        three: "Submitted on or before the due date and time."
      - description: "Documentation"
        one: "No notes on what runs or how to run it."
        two: "Notes say what you did, but not how to run it."
        three: "A short README or comments say what runs, how to run it, and what does not work yet."
      - description: "Files, organization and naming"
        one: "Files are missing, unnamed, or mixed with build output and old copies."
        two: "The needed files are there, but with extra junk or unclear names."
        three: "The needed files only, in a clear layout, with names that follow the style guide and the assignment."
  rubric:
    - weight: 12
      description: "Multi-threaded chat server: a thread is spawned for every accepted connection"
      preemerging: "The server does not run, or it handles no connection"
      beginning: "The server accepts one client but does not spawn a thread for each connection, so a second client blocks"
      progressing: "A thread is spawned per connection, but a client can still block another one in some case (for example while one waits for input)"
      proficient: "The server accepts several clients, spawns a thread for each connection, and every connection stays responsive while the others run"
    - weight: 8
      description: "Sending and receiving run asynchronously in separate threads"
      preemerging: "Sending and receiving happen in one loop, so one side must wait for the other"
      beginning: "Separate threads exist, but one side still has to wait for the other to finish before it can send"
      progressing: "Send and receive threads both work, but messages are delayed or lost in some case"
      proficient: "A sending thread and a receiving thread run at the same time on every connection, so either user can send or receive at any moment, and messages arrive in order"
    - weight: 6
      description: "A chosen quit message ends both sides gracefully"
      preemerging: "There is no quit message, so the program is stopped by killing it"
      beginning: "Typing the quit message ends your own side only, and your partner is left hanging or throws an error"
      progressing: "The quit message is sent and both sides exit, but sockets or threads are left open or an error prints"
      proficient: "The quit message is sent to your partner, both sides close their sockets and threads, and both exit with no error"
    - weight: 12
      description: "Generate a public/private key pair: two primes of 2 to 3 digits, then C, M, E and D"
      preemerging: "No key generator is written, or it does not run"
      beginning: "Keys are produced, but the primes are not prime or outside 2 to 3 digits, or C, M, E or D is computed wrongly"
      progressing: "Keys are computed correctly (C = AB, M = (A-1)(B-1), E coprime to M, D the modular inverse of E mod M) for the test case, but a key pair fails in some case or the keys are not printed"
      proficient: "A function generates a valid pair every time from two primes of 2 to 3 digits, computes C, M, E and D as the steps say, prints the public key (E, C) and the private key (D, C), and a main() tests it"
    - weight: 8
      description: "Encrypt and decrypt functions that use RSAMath.endecrypt and the keys as parameters"
      preemerging: "No encrypt or decrypt function exists"
      beginning: "One of the two functions exists, or both exist but decrypting does not return the original value"
      progressing: "Both functions return correct values for the test input, but the values are not printed, keys are hard-coded, or there is no test in main()"
      proficient: "Separate encrypt (public key E, C) and decrypt (private key D, C) functions take the key as parameters, return the value, print it, and decrypting an encrypted value returns the original"
    - weight: 10
      description: "Encrypt each character of a String with the partner's public key, and decrypt with your own private key"
      preemerging: "Messages are sent as plain text, or encryption fails on every message"
      beginning: "Some characters are encrypted and decrypted, but the message does not come back intact (for example the wrong key or C is used)"
      progressing: "A message round-trips correctly, but the receiver cannot tell when the message ends, or it fails for a case such as an empty or long message"
      proficient: "Each character is cast to its ASCII value, encrypted with the partner's E and C, sent as a long, and decrypted with your own D and C into the original message, using the end-of-message method you chose"
    - weight: 10
      description: "Public keys exchanged over the socket before messages; long integers sent; ending method written down"
      preemerging: "No keys are exchanged, so each side uses keys it was handed by hand"
      beginning: "Keys are exchanged, but messages may be sent before the partner's key is known, or the key values are mixed up"
      progressing: "Keys are exchanged first and encrypted longs are sent, but the end-of-message method (a 0 or a count) is not described"
      proficient: "Each side sends its E and C first, waits for its partner's before encrypting, sends longs instead of characters, and the way the receiver knows a message is finished is written down"
    - weight: 4
      description: "Submitted on time"
      preemerging: "Submitted more than 5 days after the due date, in final exams week (nothing is accepted then), or not before the deliverable closed 10 days after the due date"
      beginning: "Submitted 2 to 5 days after the due date, so 20% to 50% was taken off under the late policy (10% per day)"
      progressing: "Submitted within 1 day after the due date, so 10% was taken off under the late policy"
      proficient: "Submitted on or before the due date and time, with no late penalty"
    - weight: 3
      description: "Submission logistics"
      preemerging: "Nothing reached the submission place, or it is the wrong item entirely (no source files attached)"
      beginning: "Submitted, but two or more things are wrong: the course submission page in Canvas (one submission, or one per program if you split it as the Summary allows) not used as the directions say, wrong file type, more than one conflicting submission, or links that do not open"
      progressing: "Submitted in the right place and form with one small problem: a file is missing or the README link does not open"
      proficient: "Submitted once, in the right place and by the right method (the course submission page in Canvas (one submission, or one per program if you split it as the Summary allows)), in the file types the assignment names, every link opens, and the submission is complete when the grader opens it"
    - weight: 5
      description: "Documentation"
      preemerging: "No README or comments, so a grader cannot tell how to build or run the program"
      beginning: "A README or comments exist but leave out how to build and run it, or restate the code line by line (the README also gives the end-of-message method you chose and the answer to what you noticed about encrypt and decrypt)"
      progressing: "A README with build and run steps and comments or docstrings on most functions, with one gap (the README also gives the end-of-message method you chose and the answer to what you noticed about encrypt and decrypt)"
      proficient: "A README that says how to build and run the program and what to expect (the README also gives the end-of-message method you chose and the answer to what you noticed about encrypt and decrypt), plus comments or docstrings that explain the non-obvious parts of every function and class"
    - weight: 3
      description: "All required files included"
      preemerging: "Most required items are missing (the source files for the chat server and client, the RSAMath key and encrypt/decrypt code, and a README)"
      beginning: "Two or more required items are missing or will not open (source for the server, source for the client, the key code, the README)"
      progressing: "Every required item is present, but one will not open, is empty, or is the wrong version"
      proficient: "Every required item is present, opens, and is the final version: the source files for the chat server and client, the RSAMath key and encrypt/decrypt code, and a README"
    - weight: 3
      description: "Nothing extraneous"
      preemerging: "The submission is buried in unrelated material: build output and compiled files (such as .class files, dist or build folders), IDE and operating system files, copies of old versions, or secrets such as passwords or keys"
      beginning: "Several unneeded items are included (for example build output and compiled files (such as .class files, dist or build folders), IDE or operating system files, or duplicate and old copies)"
      progressing: "One unneeded item is included (for example a stray backup, an IDE folder, or a hidden system file)"
      proficient: "Only the required items are included: no build output and compiled files (such as .class files, dist or build folders), no IDE or operating system files, no duplicate or old copies, no large data files, and no passwords or keys"
    - weight: 3
      description: "Organization"
      preemerging: "Files are in one unsorted pile, code is not grouped in a way a reader can follow, and formatting is inconsistent"
      beginning: "Some structure is visible, but folders for the chat code and the key and math code is unclear or formatting changes from file to file"
      progressing: "Folders for the chat code and the key and math code is clear with minor lapses in ordering, indentation or consistent formatting"
      proficient: "Folders for the chat code and the key and math code is clear and logical, code is in a sensible order (setup, main logic, helpers), and indentation and formatting are consistent in every file"
    - weight: 3
      description: "Naming"
      preemerging: "Names are random or misleading (for example temp1, a, test2) and the submission has no recognizable name"
      beginning: "Many names do not follow the style guide or hide what a file, class or function does"
      progressing: "Names follow the style guide with a few exceptions"
      proficient: "Files, classes, functions and variables follow the style guide and say what they do, and the submission is named the way the assignment asks (course, assignment and your name or pseudonym)"
    - weight: 10
      description: "Use of first-draft feedback"
      preemerging: "No sign that the first-draft feedback was read, and the revision does not mention it."
      beginning: "The feedback is mentioned, but the revision changes little."
      progressing: "The revision changes things in response to the feedback, and a short note says what changed and why."
      proficient: "The revision responds to the feedback throughout, and a short reflection says what changed, what did not, and why."
tags:
  - socket
  - programming
  
---

This assignment is adapted from Prof. Mongan's assignments in communications and introductory cryptography \[[^1], [^2], [^3]\], and from the CS Unplugged Public Key Encryption lesson module \[[^4]\].

[^1]: William M. Mongan. 2012. An integrated introduction to network protocols and cryptography to high school students (abstract only). In Proceedings of the 43rd ACM technical symposium on Computer Science Education (SIGCSE ’12). Association for Computing Machinery, New York, NY, USA, 664. DOI:[https://doi.org/10.1145/2157136.2157364](https://doi.org/10.1145/2157136.2157364)
[^2]: William M. Mongan. 2011. Networking Applications, Protocols, and Cryptography with Java. Google CS4HS Workshop at the University of Pennsylvania, Philadelphia, PA.
[^3]: William M. Mongan. 2012. Networking Applications, Protocols, and Cryptography with Java. Tapia Workshop at the University of Pennsylvania, Philadelphia, PA.
[^4]: Bell, Witten, and Fellows. 1998. Computer Science Unplugged - Public Key Encryption. Available at [https://classic.csunplugged.org/public-key-encryption/](https://classic.csunplugged.org/public-key-encryption/)

## Part 1: A Threaded Chat Program

Begin by writing a multi-threaded chat program.  Allow users to send and receive `String` data, and use a special message (that you can decide) to quit the program.  When the user enters this quit message, be sure to send your partner the quit message, so that both sides exit gracefully!

Your program should spawn a thread whenever a connection is accepted by the server, and this thread should spawn threads to send and receive data, so that these occur asynchronously.  It is possible to re-use the connection thread as either the sending or receiving loop, such that this connection thread only needs to spawn one additional thread for the second communications loop.

## Part 2: Encrypting Messages with the RSAMath Library
The mathematics functions used in this assignment are provided in the jar file library [rsamath.jar]({{ site.baseurl }}/files/asmt-minicrypto/rsamath.jar).  First, download the jar to a location you'll remember.  To use this jar, after creating a Java project in NetBeans as usual, right-click on the project in your left project navigation pane (you can click the `Window` menu and select `Projects` if you don't see this), and click `Properties`, as shown:

![]({{ site.baseurl }}/images/netbeans/ProjectProperties.png)

Click the `Libraries` category on the left side of the window that appears.  Then click, the `+` sign next to the word `Classpath`, and click `Add JAR/Folder`, as shown:

![]({{ site.baseurl }}/images/netbeans/LibrariesAnt.png)

Finally, navigate to the jar file you downloaded earlier, and double click on it to add it to your project.  Click OK to close the window, and you're done!  

To see which functions are available in the RSAMath library, see the [Javadoc]({{ site.baseurl }}/files/asmt-minicrypto/doc/index.html).  The `RSAMath` class is implemented in the `cs4hs11.rsalibrary` package, which you can import in your program.  *If you get an error indicating that the RSAMath methods are not static, you can create an `RSAMath` object and then call the functions on the resulting object.*  Here is a listing of the methods you'll find in this library:

![RSAMath Library Methods]({{ site.baseurl }}/images/asmt-minicrypto/javadocs.png)

## Step 1: Encrypting Characters Using A Public/Private Key that We Create

### Generate a Public/Private Key Pair
Write a function to generate a public and private key pair and print these to the screen.  Write a `main()` function to test this functionality.

A number N is prime if no number from 2 to N-1 divides evenly into it.  That is, <span>\\((N (mod \; k)) \ne 0\\)</span> for all <span>\\(k \in [2, N-1]\\)</span>.

Once you generate those prine numbers (let's call them A and B), you can generate your public key (E, C) and private key (D, C).  Recall that the value C is shared between the public and private key, and that E and C are made available to others so that they can encrypt data to you.  Your private key (D, C) is needed to decrypt those values, so you must keep the value D a secret!

To generate your public key:

1. Choose two prime numbers A and B.  Make these prime numbers at least 2 digits in length, but no more than 3 digits.  In practice, the values are much larger, but this is a demonstration.
2. Compute <span>\\(C = AB\\)</span>.
3. Compute <span>\\(M = \phi(C)\\)</span> by computing `(A-1)*(B-1)`.  This will be equal to the result of the `RSAMath.totient(C)` method if your values of A and B are prime.
4. Compute E, a value co-prime to M.  The `RSAMath.coprime(M)` method can help you do this.
5. Compute D, the modular inverse of <span>\\(E (mod \; M)\\)</span>.  The `RSAMath.mod_inverse(E, M)` method can help you do this.

Here is an example:

![Key Generator]({{ site.baseurl }}/images/asmt-minicrypto/genkey.png)

So, to get started, you can compute `E` as follows:

```java
// do this import at the very top
// import cs4hs11.rsalibrary.RSAMath;

long A; // assign this to a prime number, perhaps from the Scanner or by computing one via a function
long B; // assign this to a prime number, perhaps from the Scanner or by computing one via a function
long C = A*B;

RSAMath rsa = new RSAMath();
long M = (A-1)*(B-1); // equal to rsa.totient(C), but much easier to compute! 
long E = rsa.coprime(M);
```

### Encrypt Data Using a Public Key
Given a public key (E and C) as parameters, write a function to encrypt a given value, and return the encrypted value.  Print this value to the screen.

Here is an example:

![Encryption Example]({{ site.baseurl }}/images/asmt-minicrypto/encrypt.png)

The `RSAMath.endecrypt(X, E, C)` function will help you to do this, by encrypting the value X using the encryption key E and C.  

### Decrypt Data Using a Private Key
Similarly, accept a private key (D and C) as parameters, write another function to decrypt a given value, and return that decrypted value.  Print it to the screen as well.  

The procedure is similar to that used to encrypt a value.  The `RSAMath.endecrypt(X, D, C)` function will help you to do this, by encrypting the value X using the encryption key E and C.  

Here is an example:

![Decryption Example]({{ site.baseurl }}/images/asmt-minicrypto/decrypt.png)

<details>
  <summary>What do you notice about the encryption and decryption functions you just wrote?  (Click to reveal)</summary>
  
  They're exactly the same!  They only differ in the input parameters (what values are used for the keys).  This is because the mathematics results in the computation of the modular inverse of the value.  The same function can be used on two different problems!
  
</details>

## Step 2: Communicating Secret Messages to a Partner Using Only Their Public Key
Now, write a program to accept your partner's public key, and your private key.  You can exchange keys using your socket protocol.  Read a `String`, and for each character in the `String`, obtain its ASCII value and encrypt it with your partner's public key.  Send those encrypted values to your partner.

### Encrypting a Message to Your Partner Using Their E and C Key Values

Each encrypted value X will be the ASCII value of each character in a String.  You can iterate over the characters of the string, and obtain a char value representing each character in the loop.  A char is really an integer whose value is the ASCII value of that character.  So, you can obtain the numeric ASCII value of the character by casting the `char` to a `long` (a `long` is a whole number like an `int`, but it is double the size of an `int`):

`long asciiX = (long) x; // where c is a char`

### Decrypting a Message from Your Partner Using Your D and C Key Values

Given a set of integers that are values encrypted by your partner using your public key, write a program that decrypts each of those values (using a loop!) and decrypt to the original secret message.  Decide on a way to determine when you are finished so that you exit the loop nicely.  Write down how you decided to do this!  

The procedure to do this is similar to that used to encrypt each character, except that the value to be decrypted is the encrypted value of the ASCII value used before, and the key is the private key (D, C) associated with the public key that was used to encrypt it.  You can cast the ASCII value you obtain as a `long` back to a char, and either print it or concatenate it with a `String`.  

**Hint: You will encrypt data using your partner's public key values `E` and `C`, and decrypt usnig your own private key values `D` and `C`.  The values of `C` will not be the same, since they are for two different keys (your partner's and your own)!**

When you decrypt a secret message using your own private key, you'll get back a `long`, as follows:

```java
long decrypted = RSAMath.endecrypt(encrypted, D, C);
```

You can convert the `long` back to a `char` for printing as follows:

```java
char decryptedChar = (char) decrypted;
```

## Part 3: Integrating Encrypted Traffic into Your Protocol

Modify your program to send your public key values at the start of the program over your socket, and receive your partner's public keys.  Instead of sending character data, send long integers representing each encrypted character of your user's messages.  Similarly, when receiving a message, receive these long integers, and decrypt them.

One consideration is how to let your receiver know you're finished sending encrypted values.  One way to do this is to send a 0 at the end of your transmission, which you'll note is the null terminator.  Another option is to send an int representing the number of encrypted character values you're about to transmit.  You get to choose!

## Summary

As a summary, here is what to do.  You might want to write separate programs (projects) for each of these, and export and submit each of them.  It's up to you!

- Using a multi-threaded socket connection, write a server that accepts connections from various clients, and spawns a thread for each such connection.  For each connection, spawn a sending thread and a receiving thread that allows the user to input and receive messages from their corresponding partner.  Choose a special message that will cause both sides to quit.
- Add message encryption and decryption to your program.  To do this, first generate a key to share with the class.  Share your `E` and `C` public key, but keep your `D` private key value a secret that you will use later!  
- Exchange public keys before exchanging messages over the socket.  To do this, you can have your sender thread send E and C as a first step, or have your socket send and receive E and C prior to spawning the sender and receiver threads.  Pass these values to your sender and receiver as needed, either through the constructor, or though setter methods.  You can pass the same variables to both the sender and receiver threads (for example, `partnerE` and `partnerC`), and use them to encrypt in the sender, but read them prior to your receive loop in the receiver.  Alternatively, you can pass your sender object to the constructor of your receiver, and have the receiver call a `setter` method in the sender when it receives your partner's public key `E` and `C`.
  - After your receiver reads your partner's keys, it can start the general receive loop of messages to be decrypted.  Similarly, your sender can start its loop to read your user's messages from the console, encrypt them, and send over the network.  To ensure that you don't try to encrypt any messages from the sender prior to setting your partner's encryption keys, it's a good idea to have a line like this prior to your sender thread loop: `while(this.partnerE == -1 || this.partnerC == -1);` to wait until those keys are set by the receiver.  You can set `partnerE` and `partnerC` to `-1` in the constructor of the sender thread class.
- Encrypt messages prior to sending them over the socket, and decrypt them upon receiving them over the socket.  Note that you will now receive long integers instead of characters.

## What to Turn In

1. Your Java source for the threaded chat server and client, and your key generation, encrypt and decrypt code. You may submit one project or one per program, as the Summary allows.
2. A `README` that says how to build and run the chat, which end-of-message method you chose (for example a 0 or a count), and your answer to what you noticed about the encrypt and decrypt functions.
3. Do not include `rsamath.jar` unless the instructor asks for it; say in the README where you put it so the grader can add it to the classpath.
4. Name your files and the folder or zip `<assignment>-<lastname>` (for example `minicrypto-mongan.zip`), since this page does not give its own naming rule, and use the style guide for names inside your code.
5. Submit one zip file in Canvas on the course submission page for this assignment. Do not include `.class` files, `dist` or `build` folders, or NetBeans files other than the source. Do not include build output, compiled files, IDE or operating system files, old copies, or large data files. If you submit a repository, add a `.gitignore` so these stay out.

## A Note About Export Controls

Some governments, including the United States, have [export controls on cryptographic technologies](https://en.wikipedia.org/wiki/Export_of_cryptography_from_the_United_States). 

## (Optional Reading) Additional Background

### Using the Product of Large Prime Numbers for Public and Private Keys
We will generate a public key (that we share with the public, like our map with the number sums filled in above), and a private key (that we keep to ourselves, like the solution to the Vertex Cover problem that extracts the secret meaning from our encrypted message), using the RSA Cryptosystem.  This system is based upon the product of two large prime numbers.  The private key relies on the idea that it is very difficult to obtain the original prime factors from these large products.  

Notice that many problems such as the map and the knapsack relied on modular arithmetic, using things that you've seen in school like "coprime" and "gcd."  Another difficult problem is factoring large numbers and finding large prime numbers.  How did we get the modular inverse of 588 mod 881?  It's because we made sure that they were coprime to each other.  Given numbers that don't have any factors (3 and 7, 9 and 25) in common, what's their gcd?  1 is the only number that divides them both.  This means that we can find a modular inverse of the one number mod the other number, because there exists a number <span>\\(r^{-1}\\)</span> (in this case, <span>\\(r^{-1}\\)</span> is known as the [Modular Inverse](https://en.wikipedia.org/wiki/Modular_multiplicative_inverse), not the traditional arithmetic inverse) such that <span>\\(rx = 1 (mod \; p)\\)</span>.

Some interesting relationships in mathematics (called [Fermat's Little Theorem](https://en.wikipedia.org/wiki/Fermat%27s_little_theorem)) show us that when two numbers are coprime, we can compute the modular inverse of their product r: <span>\\(r^{-1} = r^{\phi(M) - 1} (mod \; M)\\)</span>.  <span>\\(\phi(M)\\)</span> is known as [Euler's Totient Function](https://en.wikipedia.org/wiki/Euler%27s_totient_function), and it is simply a count of the number of integers 1 <= k < M that are coprime to m.  <span>\\(\phi(24) = 8\\)</span> (because the totatives of 24 are 1,5,7,11,13,17,19,23).  So for r = 588 and q = 881, as in the [Knapsack Example](https://en.wikipedia.org/wiki/Merkle%E2%80%93Hellman_knapsack_cryptosystem#Example), we can compute the modular inverse of 588 (mod 881) as follows: <span>\\(588^{-1} = 588^{\phi(881)-1} (mod \; 881)\\)</span>.  Unfortunately, it is very difficult to compute <span>\\(\phi(M)\\)</span>, and therein lies the secret!  If you generate r by multiplying together two large prime numbers that you already know (this is why [finding large prime numbers](https://en.wikipedia.org/wiki/Largest_known_prime_number) is an interesting problem!), you can generate a number for which it is too difficult to compute Euler's Totient.  You can very easily compute the Totient with a loop that counts all values from 2 to C, and increments a counter if the greatest common divisor of each value and C is 1.  Thus, you (and probably only you) can compute the modular inverse of values mod <span>\\(M = \phi(C)\\)</span>.  

For now, we can look up <span>\\(\phi(881)\\)</span> on a website like [https://web.archive.org/web/20230128101308/http://primefan.tripod.com/TotientAnswers1000.html](https://web.archive.org/web/20230128101308/http://primefan.tripod.com/TotientAnswers1000.html), but it turns out that 881 is prime, meaning that no numbers greater than 1 other than itself divide into it.  So this means <span>\\(\phi(881) = (881 - 1) = 880\\)</span> (the other 880 numbers).  So <span>\\(588^{-1} = 588^{880-1} (mod \; 881) = 588^{879} (mod \; 881) = 588^{879} (mod \; 881)\\)</span>.  That's <span>\\(1.917e+2434 (mod \; 881)\\)</span>, or 442.  See how much easier that makes the problem above to solve?  Yet, it's harder for those that don't know the base number r and the modular inverse q, so we keep those secret.  Instead, we give our partner(s) enough information to generate encrypted values to us that we can decrypt using this approach.

To generate RSA keys, first select two prime numbers A (say, 47) and B (say, 71).  Normally, A and B should be very large -- a small map was easy to break, after all!  Multiply them together and call that <span>\\(C = AB = 47 \times 71 = 3337\\)</span>.  

Now compute <span>\\(\phi(C) = \phi(AB) = \phi(A)\phi(B) = (A-1)(B-1) = 46 \times 70 = 3220\\)</span>, and call this number (the totient of C) M.  Pick an encryption key that is coprime to <span>\\(M = 3220\\)</span>.  There are mathematical ways of doing this (the [Extended Euclidean GCD Algorithm](https://en.wikipedia.org/wiki/Extended_Euclidean_algorithm)), but let's just pick one since we're using small enough numbers -- how about 79.   Take my word for now that it is easy to do, especially with a computer.  Call this <span>\\(E = 79\\)</span>.

The decryption key is the modular inverse of the encryption key <span>\\(E  (mod \; 3220)\\)</span>.  Call this <span>\\(d = 79^{-1} = 79^{\phi(3220)-1} (mod \; 3220)\\)</span>.  Recall how to do this (keep in mind that 79 is coprime to M = 3220 -- what a great idea, because we can use our formula!).  So <span>\\(r^{-1} = r^{\phi(M) -1} (mod \; M)\\)</span> works.  According to [https://web.archive.org/web/20110615120521/http://www25.brinkster.com/denshade/totient.html](https://web.archive.org/web/20110615120521/http://www25.brinkster.com/denshade/totient.html), <span>\\(\phi(M) = 1056\\)</span>, but we could compute it.  So now we have <span>\\(79^{-1} = 79^{1056 - 1} (mod \; 3220) = 791055 (mod \; 3220) = 1019\\)</span>.

The encryption key <span>\\(C = 3337\\)</span> and <span>\\(e = 79\\)</span> make up the public key.  The private key is <span>\\(d = 1019\\)</span> and <span>\\(C = 3337\\)</span>.  If we want to send the value 688, we compute <span>\\(688^{79} (mod \; 3337) = 1570\\)</span>.  To decrypt it, take <span>\\(1570^{1019} (mod \; 3337) = 688\\)</span>.  It actually works the other way, too.  We can encrypt with the private key and decrypt with the public key.  It all works because of the modular properties of relatively prime numbers. They easily "undo" each other, but it's hard to reconstruct one number from the other.  

<details>
  <summary>But why would we ever want to do that?  What value would we gain by being the only person who could encrypt something (with our private key) that the whole world could decrypt (with our public key)?  (Click to reveal)</summary>
  
  The information would not be private, because anyone could decrypt it.  However, the public could be sure that you were the only person that could have generated that data.  If we submit a document, and an exact copy of the document encrypted with our private key, the public could decrypt it and verify that it matches the non-encrypted document we sent out.  This is the basis of a digital signature!
  
</details>

The idea is that 1019 is very difficult to find even knowing <span>\\(e = 79\\)</span> and <span>\\(C = 3337\\)</span>.  That's because we'd need to be able to factor 3337 into two numbers that, when one is subtracted from each and multiplied together, give 3220 -- such that 79 is relatively prime to that number.  If factoring was easy, we could try every number until we found it.  Luckily, it isn't so easy.   Still, cryptosystems are subject to attacks similar to those you do in the newspaper, and there are some tricks (padding, salting) to dealing with that.  What would you do?  Some devices like RSA keys generate RSA values every minute.  This is because we believe that even if these numbers can be factored, it would take more than a minute to do so, and thus the security maintained.

### An Unplugged Activity
If you had to pass secret messages around the room, but had to do so by passing notes to the people immediately adjacent to you, how could you go about "securing" the messages so that only your partner at the other side of the room could read your note?  You and your partner would have to agree on some encoding for the message.  Many such encodings exist:

- [Caesar Cipher](https://en.wikipedia.org/wiki/Caesar_cipher)
- [One-Time Pad](https://en.wikipedia.org/wiki/One-time_pad)
- [Linear Feedback Shift Register](https://en.wikipedia.org/wiki/Linear-feedback_shift_register)
- [The Enigma Machine](https://en.wikipedia.org/wiki/Enigma_machine)

One limitation is that you and your partner must agree upon the details of the encoding.  But how do you exchange that information?  You'd have to pass it through your neighbors again, and thus would not be a secret.  Public Key Cryptography provides us with mechanisms by which we can generate a key (a basis for an encoding), and make just enough information about it publicly available that others can use it to secure messages to us.  Everyone gets to see this information - it's enough to encrypt a message, but, amazingly, it's not enough to decrypt it!  Often, these cryptosystems are used to generate and send symmetric keys like the ones above, and this is the subject of secure [Key Exchange](https://en.wikipedia.org/wiki/Key_exchange) algorithms.

We need a scheme whereby the sender can know something public - everyone can know it!  Knowing the public part tells you nothing about how to decode a message, but actually allows you to encode the message for the recipient to secretly decode.  The secret is never shared, so it is never transmitted.  How can we do this?  The idea is to generate a piece of information that contains the mechanism for encryption and decryption, but in such a way that it is very difficult to extract that mechanism - this is akin to extracting the original ingredients from a stew.  For example, William Stanley Jevons proposed in 1874 that it is very difficult to identify two numbers that, when multiplied together, would result in [Jevons's Number: 8,616,460,799](https://en.wikipedia.org/wiki/William_Stanley_Jevons#Jevons's_number).  Given enough time, you might determine that the two numbers are 89,681 and 96,079 (which each happen to be prime numbers, so there are no other factors aside from Jevons's Number itself and 1); however, you could imagine this becoming more and more difficult as the target number gets larger and larger.  As another example, we could use difficult-to-compute graph algorithms like the [Vertex Cover](https://en.wikipedia.org/wiki/Vertex_cover) problem as shown in this [example](https://classic.csunplugged.org/wp-content/uploads/2014/12/unplugged-18-public_key_encryption_0.pdf).

Try sending a message to a classmate.  Every character in your word is a number, according to the American Standard Code for Information Interchange (ASCII) table below.  As a CS-Unplugged style example, come up with a set of 16 numbers that add up to one of your ASCII values, and put those numbers randomly on the map, labeling each vertex.  This is easy to break, though, since the original value is just the sum of these numbers!  Instead, take each vertex and its neighbors (there should be 4 nodes each), add up those numbers, and replace each vertex with that sum.  Erase or start a new map so that the original numbers can't be seen.  Give that resulting map to another student.  Can your classmate decode the message?  They should not be able to.  Now give it to the student with the private map (the solution to the vertex cover problem - which is difficult to compute, but gives the set of nodes that together touch all the other nodes exactly once).  That student adds up only the values on the larger vertices, which is the sum of the values of each node plus the nodes they touch (which is all of them, because they're the vertex cover nodes!), yielding the original ASCII value.  Your partner can easily decode the message.  This works by carefully constructing the map such that the highlighted vertices on the private map consist of the nodes that touch all vertices on the graph exactly once.  This can be a difficult problem to solve if it is not provided in advance.  It is breakable, though, using high school math techniques (systems of equations), in which t(i) = some partial sum of vertex values, knowing the summed values of the vertices and the neighbors on the map.  Nevertheless, it is a start.  We need another problem that is easy to set up but hard to break without the key.

![ASCII Table from Wikipedia](https://commons.wikimedia.org/w/index.php?title=Special:Redirect/file/ASCII-Table-wide.svg

#### Another Example: The Knapsack Problem

A [similar exercise](https://nrich.maths.org/2199) can be accomplished with an actual cryptosystem using the [Knapsack Problem](https://en.wikipedia.org/wiki/Knapsack_problem).  This system was devised by Whitfield Diffie, Martin Hellman, and Ralph Merkle and is known as the [Merkle-Hellman Knapsack Cryptosystem](https://en.wikipedia.org/wiki/Merkle%E2%80%93Hellman_knapsack_cryptosystem).  It was broken by Adi Shamir, who is the "S" (along with Ron Rivest and Leonard Adleman) in the [RSA Cryptosystem](https://en.wikipedia.org/wiki/RSA_(cryptosystem)) that we will explore in this assignment!  Diffie, Hellman, and Merkle also developed the [Diffie-Hellman Key Exchange](https://en.wikipedia.org/wiki/Diffie%E2%80%93Hellman_key_exchange) algorithm (although they may not have been the first to do so) for exchanging keys over an insecure channel.

Try generating a public/private key and a message using the [Merkle Hellman Knapsack Cryptosystem](https://en.wikipedia.org/wiki/Merkle%E2%80%93Hellman_knapsack_cryptosystem#Example).
